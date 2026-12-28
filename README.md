import { expect, type Page, test } from '@playwright/test';

const DEFAULT_PRODUCT_URL =
  '/?page=retailLoanProduct&clientId=1086338415&retailLoanProductId=30a415bb-a63d-4de7-b410-57d80654e0e0';
const OPERATION_NAME = 'Регистрация ЧДП/ПДП';

const setupCleanMocks = async (page: Page) => {
  // 1. Патчим любой JSON (независимо от content-type x-unknown) в */detail и */list, чтобы заполнить $productNumber
  await page.route('**/{detail,list}', async (route) => {
    const response = await route.fetch();
    try {
      const json = await response.json();

      // Если это массив продуктов или объект с data/items — проставляем number везде
      const patchProduct = (obj: any): any => {
        if (!obj || typeof obj !== 'object') return obj;
        if (Array.isArray(obj)) return obj.map(patchProduct);
        return {
          ...obj,
          ...(obj.id || obj.retailLoanProductInstance || obj.system ? { number: 'V625/0000-0012311' } : {}),
          ...(obj.retailLoanProductInstance
            ? {
                retailLoanProductInstance: {
                  ...obj.retailLoanProductInstance,
                  number: 'V625/0000-0012311',
                },
              }
            : {}),
          ...(obj.data ? { data: patchProduct(obj.data) } : {}),
          ...(obj.items ? { items: patchProduct(obj.items) } : {}),
          ...(obj.products ? { products: patchProduct(obj.products) } : {}),
        };
      };

      await route.fulfill({
        response,
        json: patchProduct(json),
      });
    } catch {
      await route.fulfill({ response });
    }
  });

  // 2. Патчим даты в профиле (getLoanDetails)
  await page.route('**/v1/prodProfile/getLoanDetails', async (route) => {
    const response = await route.fetch();
    const json = await response.json();

    await route.fulfill({
      response,
      json: {
        ...json,
        data: {
          ...json.data,
          loanDetail: {
            ...json.data?.loanDetail,
            openDate: '2023-01-05',
            expireDate: '2028-11-29',
            planningPaymentDate: '2027-01-15',
            endPaymentDate: '2028-11-29',
            finalPaymentDate: '2028-11-29',
            lastPaymentDate: '2026-12-05',
          },
        },
      },
    });
  });

  // 3. Отдаем пустой список действующих заявок
  await page.route('**/v1/earlyRepayment/getOrderList', async (route) => {
    await route.fulfill({
      status: 200,
      json: {
        metadata: {},
        data: { orders: [] },
      },
    });
  });

  // 4. Мокаем список требований
  await page.route('**/v1/prod-processor/requirements/list', async (route) => {
    await route.fulfill({
      status: 200,
      json: {
        metadata: {},
        data: { requirements: [] },
      },
    });
  });

  // 5. Мокаем отправку заявки при нажатии на "Выполнить"
  await page.route('**/v1/earlyRepayment/**', async (route) => {
    const url = route.request().url();
    if (url.endsWith('/getOrderList') || url.includes('plan-operation')) {
      return route.fallback();
    }

    await route.fulfill({
      status: 200,
      json: {
        metadata: {},
        data: { applicationId: 'test-app-id-123' },
      },
    });
  });
};

const openOperation = async (page: Page) => {
  await page.goto(DEFAULT_PRODUCT_URL);

  await page.getByRole('button', { name: 'Операции' }).click();

  const searchInput = page.getByPlaceholder('Выберите операцию');
  await expect(searchInput).toBeVisible();
  await searchInput.fill(OPERATION_NAME);

  await page.getByText(OPERATION_NAME).last().click({ force: true });

  await expect(page.getByRole('heading', { name: OPERATION_NAME })).toBeVisible();
};

test.describe('КД: Регистрация ЧДП/ПДП', () => {
  test.setTimeout(60_000);

  test('закрывает операцию по кнопке Отменить и возвращает на карточку КД', async ({ page }) => {
    await openOperation(page);

    await page.getByText('Отменить', { exact: true }).click();
    await expect(page.getByText('Информация о продукте')).toBeVisible();
  });

  test('отображает основные параметры и блокирует выполнение при пустой форме', async ({ page }) => {
    await openOperation(page);

    await expect(page.locator('input[name="earlyRepaymentDate"]')).toBeVisible();
    await expect(page.locator('input[name="operationBasis"]')).toBeVisible();
    await expect(page.locator('input[name="earlyRepaymentTotalAmount"]')).toBeVisible();

    await expect(page.locator('button', { hasText: 'Выполнить' })).toBeDisabled();
  });

  test('блокирует выполнение при вводе даты ДП раньше допустимого диапазона', async ({ page }) => {
    await openOperation(page);

    const dateInput = page.locator('input[name="earlyRepaymentDate"]');
    await dateInput.fill('01.01.2020');
    await dateInput.blur();

    await page.locator('input[name="operationBasis"]').fill('Заявление клиента');
    await page.locator('input[name="earlyRepaymentTotalAmount"]').fill('1000');

    const registerRow = page.getByRole('row', { name: /47422_FL_Loan_Correction/i });
    await registerRow.locator('input[type="radio"]').click({ force: true });

    await expect(page.locator('button', { hasText: 'Выполнить' })).toBeDisabled();
  });

  test('показывает ошибку, если по договору есть неотмененные заявки (дефолтный мок WireMock)', async ({ page }) => {
    await openOperation(page);

    const dateInput = page.locator('input[name="earlyRepaymentDate"]');
    await dateInput.fill('15.11.2025');
    await dateInput.blur();

    await expect(page.getByText(/По договору есть неотмененные заявки/i)).toBeVisible();
    await expect(page.locator('button', { hasText: 'Выполнить' })).toBeDisabled();
  });

  test('успешно заполняет форму и регистрирует ЧДП/ПДП со счета регистра', async ({ page }) => {
    await setupCleanMocks(page);
    await openOperation(page);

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
