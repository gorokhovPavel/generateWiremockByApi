import { expect, type Page, test } from '@playwright/test';

const DEFAULT_PRODUCT_URL =
  '/?page=retailLoanProduct&clientId=1086338415&retailLoanProductId=30a415bb-a63d-4de7-b410-57d80654e0e0';
const OPERATION_NAME = 'Регистрация ЧДП/ПДП';

const setupCleanMocks = async (page: Page) => {
  // 1. Подменяем только даты в профиле, чтобы можно было выбрать дату в 2026 году
  await page.route('**/v1/prodProfile/getLoanDetails', async (route) => {
    await route.fulfill({
      status: 200,
      json: {
        result: 'OK',
        data: {
          loanDetail: {
            number: 'V623/0000-0000982',
            openDate: '2023-01-05',
            expireDate: '2028-11-29',
            planningPaymentDate: '2027-01-15',
            endPaymentDate: '2028-11-29',
            finalPaymentDate: '2028-11-29',
            lastPaymentDate: '2026-12-05',
            contractType: 'CONSUMER',
          },
        },
      },
    });
  });

  // 2. Отдаем пустой список действующих заявок (остальные ручки идут в WireMock как есть)
  await page.route('**/v1/earlyRepayment/getOrderList', async (route) => {
    await route.fulfill({
      status: 200,
      json: {
        metadata: {},
        data: { orders: [] },
      },
    });
  });
};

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

    await page.locator('input[name="operationBasis"]').fill('Заявление клиента');
    await page.locator('input[name="earlyRepaymentTotalAmount"]').fill('1000');

    const registerRow = page.getByRole('row', { name: /47422_FL_Loan_Correction/i });
    await registerRow.locator('input[type="radio"]').click({ force: true });

    await expect(page.locator('button', { hasText: 'Выполнить' })).toBeDisabled();
  });

  test('показывает ошибку, если по договору есть неисполненные заявки (дефолтный мок WireMock)', async ({ page }) => {
    // Вводим дату внутри диапазона WireMock (до 29.11.2025), чтобы пройти валидацию поля и дойти до проверки заявок
    const dateInput = page.locator('input[name="earlyRepaymentDate"]');
    await dateInput.fill('15.11.2025');
    await dateInput.blur();

    await expect(page.getByText(/По договору есть неисполненные заявки/i)).toBeVisible();
    await expect(page.locator('button', { hasText: 'Выполнить' })).toBeDisabled();
  });

  test('успешно заполняет форму и регистрирует ЧДП/ПДП со счета регистра', async ({ page }) => {
    await setupCleanMocks(page);

    // Заполняем основные параметры (дата в пределах обновленного мока до 2028 года)
    const dateInput = page.locator('input[name="earlyRepaymentDate"]');
    await dateInput.fill('28.12.2026');
    await dateInput.blur();

    await page.locator('input[name="operationBasis"]').fill('Заявление клиента');

    const amountInput = page.locator('input[name="earlyRepaymentTotalAmount"]');
    await amountInput.fill('1000');
    await amountInput.blur();

    // Выбираем рублевый регистр в таблице
    const registerRow = page.getByRole('row', { name: /47422_FL_Loan_Correction/i });
    await registerRow.locator('input[type="radio"]').click({ force: true });

    // Нажимаем кнопку выполнения
    const submitButton = page.locator('button', { hasText: 'Выполнить' });
    await expect(submitButton).toBeEnabled();
    await submitButton.click();

    // Проверяем возврат на карточку кредитного продукта
    await expect(page.getByText('Информация о продукте')).toBeVisible();
  });
});
