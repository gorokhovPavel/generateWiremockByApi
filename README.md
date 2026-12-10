interface MaskAccountOptions {
  visibleStart?: number;
  visibleEnd?: number;
  maskChar?: string;
  maskLength?: number;
}

export const maskAccountNumber = (
  accountNumber?: string | null,
  options: MaskAccountOptions = {}
): string => {
  if (!accountNumber) return '';

  const {
    visibleStart = 5,
    visibleEnd = 4,
    maskChar = '*',
    maskLength = 4,
  } = options;

  const cleaned = accountNumber.replace(/\s+/g, '');

  // Если счёт уже замаскирован или между началом и концом нечего прятать — возвращаем как есть
  if (cleaned.includes(maskChar) || cleaned.length <= visibleStart + visibleEnd) {
    return cleaned;
  }

  const start = cleaned.slice(0, visibleStart);
  const end = cleaned.slice(-visibleEnd);
  const mask = maskChar.repeat(maskLength);

  return `${start}${mask}${end}`;
};

//

import { maskAccountNumber } from 'shared/utils/maskAccountNumber';

export interface BuildEarlyRepaymentTitleParams {
  lastName?: string | null;
  firstName?: string | null;
  middleName?: string | null;
  accountNumber?: string | null;
  productNumber?: string | null;
  totalAmount?: number | string | null;
  operationBasis?: string | null;
}

export const buildEarlyRepaymentTitle = ({
  lastName,
  firstName,
  middleName,
  accountNumber,
  productNumber,
  totalAmount,
  operationBasis,
}: BuildEarlyRepaymentTitleParams): string => {
  // 1. ФИО (без отчества не будет двойного пробела)
  const fullName = [lastName, firstName, middleName]
    .map((part) => part?.trim())
    .filter(Boolean)
    .join(' ');

  // 2. Маскированный счёт (47423****3456)
  const maskedAccount = maskAccountNumber(accountNumber);

  // 3. Сумма с двумя знаками после точки (5000.00), с защитой от строк вида "7 000,50"
  const normalizedAmount =
    typeof totalAmount === 'string'
      ? totalAmount.replace(/\s+/g, '').replace(',', '.')
      : totalAmount;
  const numericAmount = Number(normalizedAmount ?? 0);
  const formattedAmount = Number.isFinite(numericAmount)
    ? numericAmount.toFixed(2)
    : '0.00';

  // 4. Основание операции (убираем дубли точек и лишний пробел, если поле пустое)
  const cleanBasis = operationBasis?.trim().replace(/\.+$/, '') ?? '';
  const basisPart = cleanBasis ? ` ${cleanBasis}.` : '';

  return `Проведите операцию досрочного погашения индивидуального графика клиента ${fullName} со счета ${maskedAccount} по КД №${productNumber ?? ''} за счет страховых средств в размере ${formattedAmount}.${basisPart}`;
};

//

title: buildEarlyRepaymentTitle({
  lastName: client?.lastName,
  firstName: client?.firstName,
  middleName: client?.middleName,
  accountNumber: openedAccount47423?.retailLoanProductInstanceAccount?.account?.number,
  productNumber,
  totalAmount,
  operationBasis,
}),

//

# Шпаргалка: Сборка `title` для инициализации ЧДП/ПДП (страховые выплаты)

## Куда отправляем итоговый результат
- **Метод BFF:** `POST /v1/earlyRepayment/initialization`
- **Поле в payload:** `ruVtbRetailLoanDtoRequestEarlyRepaymentInitializationEarlyRepaymentOrderIn.data.title`
- **Файл на фронте:** `attachInitializationNewOrderEarlyRepaymentFx.ts`

## Итоговый шаблон строки
> Проведите операцию досрочного погашения индивидуального графика клиента **[ФИО]** со счета **[Счет]** по КД №**[Номер КД]** за счет страховых средств в размере **[Сумма]**. **[Основание операции]**.

---

## Откуда какие данные берём

| Переменная | Источник (Эндпоинт / UI) | Путь до поля в ответе / сторе | Правило форматирования |
| :--- | :--- | :--- | :--- |
| **ФИО клиента** | `POST /v1/client-card/client/search` | `lastName`, `firstName`, `middleName` | Склеить через пробел. Если `middleName` пустое — пропустить без лишнего пробела. |
| **Счёт списания** | `POST /v1/account/open` | `retailLoanProductInstanceAccount.account.number` (в сторе `openedAccount47423`) | Маскировать: первые 5 цифр + `****` + последние 4 цифры (`47423****3456`). |
| **Номер КД** | `POST /v1/prod-processor/list` | `number` (в `mapParams` уже прокинут как `productNumber`) | Передать без изменений (пример: `623/56738`). |
| **Общая сумма** | UI / Стор формы | Поле «Общая сумма досрочного погашения» | Привести к числу с 2 знаками после точки (`.toFixed(2)`, пример: `5000.00`). |
| **Основание** | UI / Стор формы | Поле «Основание операции» (`operationBasis`) | Текст из инпута; следить, чтобы в конце была ровно одна точка. |
