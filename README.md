# Контекст и технические грабли E2E: экран «Регистрация ЧДП/ПДП»

## 1. Цель, стек и команды запуска
* **Бизнес-цель:** Собрать надёжную регрессионную страховку (характеризационные E2E-тесты) перед безопасным распилом монолитной модели `model/earlyRepayment.ts` (~1200–1500 строк) на независимые модули и либы, так как ресурсов на ручной регресс нет.
* **Стек:** React, TypeScript, Effector, корпоративный UI-кит (Admiral), Playwright (`@playwright/test`), локальный WireMock (`http://localhost:8080`), сборщик `rsbuild` (Module Federation на `localhost:3002`).
* **Команды:**
  * Запуск WireMock: `npm run wiremock` (или `start:wiremock`).
  * Синхронизация моков с `wiremock/api-docs.yaml`: `npm run wiremock:gen` (скрипт `scripts/generate-wiremock.mjs` с умным мержем и отчётом `wiremock/generation-report.md`).
  * Консольный запуск тестов: `npx playwright test early-repayment.spec.ts`
  * Интерактивный режим (строго в 1 воркер для стабильности трейсов на Windows): `npx playwright test early-repayment.spec.ts --ui --workers=1`
  * HTML-отчёт: `npx playwright show-report`

---

## 2. Структура модуля `early-repayment`
* **Путь:** `src/pages/retail-loan-product/operations/early-repayment/`
* **Компоненты (`ui/`):**
  * `EarlyRepaymentPage.tsx` — обёртка `<Operation.View>` с кнопками `Отменить` и `Выполнить`.
  * `MainParams` — базовые поля формы:
    * `input[name="earlyRepaymentDate"]` — «Дата досрочного погашения».
    * `input[name="operationBasis"]` — «Основание операции».
    * `input[name="earlyRepaymentTotalAmount"]` — «Общая сумма досрочного погашения» (видна только при `$isNotIndividualType === false`).
  * `InformationBlock` — баннеры «Операция не может быть исполнена» (ошибка) и «Обратите внимание» (предупреждение).
  * `RepaymentSource` — выбор счёта погашения, таблица регистров (`RetailLoanProductRegistersTable.View`), поиск счетов клиента / третьего лица (Фамилия, Имя, Отчество, кнопка «Найти»).
  * `Orders` и `CalculationResults` — блоки для неиндивидуального клиента (`$isNotIndividualType === true`): «Вид заявки» (ЧДП/ПДП), «Источник финансирования», «Список расписания», кнопка «Рассчитать», таблица результатов расчёта.
* **Модель и логика (`model/` и `lib/`):**
  * `model/earlyRepayment.ts` — главная модель (~1200–1500 строк): загрузка (`gate.open`), каскад проверок при изменении даты (`validateOrderParamsFx` с дебаунсом 500 мс), ветвление сабмита.
  * `lib/validators.ts` — валидаторы: `validateProductDates.ts`, `validateRepaymentRequirements.ts`, `validateAccountOperations.ts`.
  * `api/` — эффекты поверх `RetailLoanProductApi`: `attachGetLoanDetailsFx.ts`, `attachGetOrderEarlyRepaymentFx.ts`, `attachGetRepaymentRequirementsFx.ts`, `attachRegisterEarlyRepaymentOrderFx.ts`, `attachInitialisationNewOrderEarlyRepaymentFx.ts`.

---

## 3. Критические грабли и готовые решения
1. **Правильные URL:**
   * Карточка КД: `/?page=retailLoanProduct&clientId=1086338415&retailLoanProductId=30e415bb-a63d-4de7-b410-57d80654e0e0` (`clientId` строго с маленькой `c`).
   * После перехода в операцию URL меняется на `/?page=retailLoanProductEarlyRepaymentTranchesOperation&clientId=1086338415&retailLoanProductId=30e415bb-a63d-4de7-b410-57d80654e0e0`.
2. **Изоляция моков в тестах:**
   * Конфиги WireMock нужны для живой разработки — в тестах файлы WireMock **не трогаем**, все переопределения делаем изолированно через `page.route(/\/v1\//, ...)`.
   * **Важно:** Перехватываем только `/\/v1\//`, а **не** `'**/*'`, иначе тормозят и падают трейсы при загрузке статики `rsbuild`.
3. **Заголовок `Content-Type: x-unknown` в WireMock:**
   * WireMock отдаёт JSON с заголовком `x-unknown`. При перехвате через `route.fetch()` не проверяем `content-type`, а читаем тело через `await response.text()` и парсим через `try { JSON.parse(rawText) } catch {}`.
