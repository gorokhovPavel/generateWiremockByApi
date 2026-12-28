# 01. Контекст и технические грабли E2E: экран «Регистрация ЧДП/ПДП»

## 1. Стек и команды запуска
* **Цель:** Покрыть ключевые сценарии и ветвления экрана «Регистрация ЧДП/ПДП» (`early-repayment`) E2E-тестами на Playwright перед распилом монолитной модели `model/earlyRepayment.ts` (~1200 строк).
* **Стек:** React, TypeScript, Effector, корпоративный UI-кит (Admiral), Playwright (`@playwright/test`), локальный WireMock (`http://localhost:8080`), сборщик `rsbuild`.
* **Команды:**
  * Запуск одного файла: `npx playwright test early-repayment.spec.ts`
  * Интерактивный режим: `npx playwright test early-repayment.spec.ts --ui`
  * Отчёт со скриншотами: `npx playwright show-report`

---

## 2. Структура модуля `early-repayment`
Путь: `src/pages/retail-loan-product/operations/early-repayment/`
* **`ui/`**
  * `EarlyRepaymentPage.tsx` — обёртка `<Operation.View>` с кнопками `Отменить` и `Выполнить`.
  * `MainParams` — базовые поля формы:
    * `input[name="earlyRepaymentDate"]` — «Дата досрочного погашения»
    * `input[name="operationBasis"]` — «Основание операции»
    * `input[name="earlyRepaymentTotalAmount"]` — «Общая сумма досрочного погашения» (видна только при `$isNotIndividualType === false`)
    * Баннеры `InformationBlock` — «Операция не может быть исполнена» (ошибка) и «Обратите внимание» (предупреждение).
  * `RepaymentSource` — выбор типа счёта погашения, таблица регистров (`RetailLoanProductRegistersTable.View`), поиск счетов клиента / третьего лица («Фамилия», «Имя», «Отчество», кнопка «Найти»).
  * `Orders` и `CalculationResults` — блоки для неиндивидуального клиента (`$isNotIndividualType === true`): «Вид заявки», «Источник финансирования», «Список заявлений», кнопка «Рассчитать», таблица результатов расчёта.
* **`model/earlyRepayment.ts`** — главная модель (~1200 строк): загрузка (`Gate.open`), каскад проверок при изменении даты (`validateOrderParamsFx` с дебаунсом 500 мс), ветвление сабмита.
* **`lib/validators/`** — чистые валидаторы: `validateProductDates.ts`, `validateRepaymentRequirements.ts`, `validateAccountOperations.ts`.
* **`api/`** — эффекты поверх `RetailLoanProductApi`: `attachGetLoanDetailsFx.ts`, `attachGetOrderEarlyRepaymentFx.ts`, `attachGetRepaymentRequirementsFx.ts`, `attachRegisterEarlyRepaymentOrderFx.ts`, `attachInitializationNewOrderEarlyRepaymentFx.ts`.

---

## 3. Критические грабли и готовые решения
1. **Регистр `clientId` в URL:**
   * Карточка КД: `/?page=retailLoanProduct&clientId=1086338415&retailLoanProductId=30a415bb-a63d-4de7-b410-57d80654e0e0` (`clientId` строго с маленькой `c`).
   * После перехода в операцию URL меняется на `/?page=retailLoanProductEarlyRepaymentTranchesOperation&clientId=1086338415&retailLoanProductId=43a3af09-a5a0-4624-ac78-2c0caa4b066b`.
2. **WireMock не трогаем:**
   * Конфиги WireMock нужны для живой разработки. Все моки делаем изолированно в тестах через `page.route(...)`.
3. **Заголовок `Content-Type: x-unknown` в WireMock:**
   * WireMock отдаёт JSON с заголовком `x-unknown`. При перехвате через `route.fetch()` не проверяем `content-type`, а читаем тело через `await response.text()` и парсим через `try { JSON.parse(rawText) } catch {}`.
4. **Баг с `$productNumber === null` при клике на «Выполнить»:**
   * Эффект `attachRegisterEarlyRepaymentOrderFx` падает с `assertDefined(productNumber, 'productNumber')`.
   * Значение берётся из `$selectedRetailLoanProduct` (`src/entities/retail-loan-product/model/retailLoanProduct.ts`), который ищет договор по `id` в массиве `retailLoanProductInstance`. В WireMock у этого `id` поле `number` равно `null`.
   * **Решение:** В позитивных тестах (до `page.goto`) рекурсивно вшивать `number: 'V625/0000-0012311'` в любой XHR/Fetch-ответ, где встречается `id` продукта (`30a415bb-...` или `43a3af09-...`) или `number === null`.
5. **Каскад проверок при вводе даты (`validateOrderParamsFx`):**
   * *Шаг 1 (`**/v1/prodProfile/getLoanDetails`):* проверяет `openDate`, `expireDate`, `planningPaymentDate` и диапазон `[openDate, expireDate]`. В WireMock `expireDate = "2025-11-29"`, поэтому для дат в 2026+ году нужно патчить даты в `getLoanDetails`.
   * *Шаг 2 (`**/v1/earlyRepayment/getOrderList`):* в WireMock возвращает 2 активные заявки (`CREATED` и `PROCESSING`) -> вылезает баннер *«По договору есть неотмененные заявки позднее текущей даты...»*. Для Happy Path мокаем ответом `{ metadata: {}, data: { orders: [] } }`.
   * *Шаг 3 (`**/v1/prod-processor/requirements/list`):* в WireMock нет заглушки (запрос зависает в `pending`, крутя спиннер). Обязательно мокать ответом `{ metadata: {}, data: { requirements: [] } }`.
6. **Надёжные локаторы и таймауты:**
   * Кнопка «Отменить»: `page.getByText('Отменить', { exact: true })`.
   * Кнопка «Выполнить»: `page.locator('button', { hasText: 'Выполнить' })`.
   * Инпуты искать строго по `input[name="..."]`.
   * Радиокнопка регистра: `row.locator('input[type="radio"]').click({ force: true })`.
   * В `test.describe` ставить `test.setTimeout(60_000)`.
