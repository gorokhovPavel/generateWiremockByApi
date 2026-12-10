
// shared/utils/maskAccountNumber.ts (или в ваш общий файл утилит)

export const maskAccountNumber = (accountNumber?: string | null): string => {
  if (!accountNumber) return '';

  const trimmed = accountNumber.trim();

  // Если счёт уже замаскирован или слишком короткий — возвращаем как есть
  if (trimmed.includes('*') || trimmed.length < 9) {
    return trimmed;
  }

  return `${trimmed.slice(0, 5)}****${trimmed.slice(-4)}`;
};


// pages/retail-loan-product/operations/insurance-accounting-compensation/lib/buildEarlyRepaymentTitle.ts
import { maskAccountNumber } from 'shared/utils/maskAccountNumber'; // поправь путь под свой алиас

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
  // 1. ФИО (убираем пустые значения, чтобы не было двойных пробелов без отчества)
  const fullName = [lastName, firstName, middleName]
    .map((part) => part?.trim())
    .filter(Boolean)
    .join(' ');

  // 2. Маскированный счёт (47423****3456)
  const maskedAccount = maskAccountNumber(accountNumber);

  // 3. Сумма с двумя знаками после точки (5000.00)
  const numericAmount = Number(totalAmount ?? 0);
  const formattedAmount = Number.isFinite(numericAmount)
    ? numericAmount.toFixed(2)
    : '0.00';

  // 4. Основание операции (убираем точку в конце, если юзер ввёл её сам, чтобы не было "..")
  const cleanBasis = operationBasis?.trim().replace(/\.+$/, '') ?? '';

  return `Проведите операцию досрочного погашения индивидуального графика клиента ${fullName} со счета ${maskedAccount} по КД №${productNumber ?? ''} за счет страховых средств в размере ${formattedAmount}. ${cleanBasis}.`;
};

title: buildEarlyRepaymentTitle({
  lastName: client?.lastName,
  firstName: client?.firstName,
  middleName: client?.middleName,
  accountNumber: openedAccount47423?.retailLoanProductInstanceAccount?.account?.number,
  productNumber,
  totalAmount,
  operationBasis,
}),

