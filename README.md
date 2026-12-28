import { expect, test } from '@playwright/test';

const DEFAULT_PRODUCT_URL =
  '/?page=retailLoanProduct&clientId=1086338415&retailLoanProductId=30a415bb-a63d-4de7-b410-57d80654e0e0';
const OPERATION_NAME = 'Регистрация ЧДП/ПДП';

test.describe('КД: Регистрация ЧДП/ПДП', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto(DEFAULT_PRODUCT_URL);

    // 1. Открываем меню операций и переходим на экран регистрации ЧДП/ПДП
    await page.getByRole('button', { name: 'Операции' }).click();

    const searchInput = page.getByPlaceholder('Выберите операцию');
    await expect(searchInput).toBeVisible();
    await searchInput.fill(OPERATION_NAME);

    await page.getByText(OPERATION_NAME).last().click({ force: true });

    // 2. Ждем открытия страницы операции
    await expect(page.getByRole('heading', { name: OPERATION_NAME })).toBeVisible();
  });

  test('закрывает операцию по кнопке Отменить и возвращает на карточку КД', async ({ page }) => {
    await page.getByText('Отменить', { exact: true }).click();

    await expect(page.getByText('Информация о продукте')).toBeVisible();
  });

  test('отображает основные параметры и блокирует выполнение при пустой форме', async ({ page }) => {
    await expect(page.locator('input[name="earlyRepaymentDate"]')).toBeVisible();
    await expect(page.locator('input[name="operationBasis"]')).toBeVisible();
    await expect(page.locator('input[name="earlyRepaymentTotalAmount"]')).toBeVisible();

    await expect(page.locator('button', { hasText: 'Выполнить' })).toBeDisabled();
  });

  test('блокирует выполнение при вводе даты ДП раньше допустимого диапазона', async ({ page }) => {
    const dateInput = page.locator('input[name="earlyRepaymentDate"]');
    await dateInput.fill('01.01.2020');
    await dateInput.blur();

    // Заполняем остальные поля валидно, чтобы убедиться, что именно дата блокирует форму
    await page.locator('input[name="operationBasis"]').fill('Заявление клиента');
    await page.locator('input[name="earlyRepaymentTotalAmount"]').fill('1000');

    const registerRow = page.getByRole('row', { name: /47422_FL_Loan_Correction/i });
    await registerRow.locator('input[type="radio"]').click({ force: true });

    await expect(page.locator('button', { hasText: 'Выполнить' })).toBeDisabled();
  });

  test('успешно заполняет форму и регистрирует ЧДП/ПДП со счета регистра', async ({ page }) => {
    // 1. Заполняем основные параметры по точным name из MainParams.tsx
    const dateInput = page.locator('input[name="earlyRepaymentDate"]');
    await dateInput.fill('25.06.2023');
    await dateInput.blur();

    await page.locator('input[name="operationBasis"]').fill('Заявление клиента');

    const amountInput = page.locator('input[name="earlyRepaymentTotalAmount"]');
    await amountInput.fill('1000');
    await amountInput.blur();

    // 2. Кликаем именно по радиокнопке в строке нужного регистра
    const registerRow = page.getByRole('row', { name: /47422_FL_Loan_Correction/i });
    await registerRow.locator('input[type="radio"]').click({ force: true });

    // 3. Нажимаем кнопку выполнения
    const submitButton = page.locator('button', { hasText: 'Выполнить' });
    await expect(submitButton).toBeEnabled();
    await submitButton.click();

    // 4. Проверяем возврат на карточку кредитного продукта
    await expect(page.getByText('Информация о продукте')).toBeVisible();
  });
});
