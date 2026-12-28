import { expect, type Page, test } from '@playwright/test';

const DEFAULT_PRODUCT_URL =
  '/?page=retailLoanProduct&clientId=1086338415&retailLoanProductId=30a415bb-a63d-4de7-b410-57d80654e0e0';
const OPERATION_NAME = 'Регистрация ЧДП/ПДП';

const PRODUCT_IDS = new Set([
  '30a415bb-a63d-4de7-b410-57d80654e0e0',
  '43a3af09-a5a0-4624-ac78-2c0caa4b066b',
]);

// Рекурсивно вшивает number в любой объект продукта по ID или если number === null
const patchJsonRecursively = (node: any): any => {
  if (!node || typeof node !== 'object') return node;
  if (Array.isArray(node)) return node.map(patchJsonRecursively);

  const result: Record<string, any> = {};
  for (const [key, value] of Object.entries(node)) {
    result[key] = patchJsonRecursively(value);
  }

  const isTargetProduct = typeof result.id === 'string' && PRODUCT_IDS.has(result.id);
  const hasNullNumber = 'number' in result && result.number === null;

  if (isTargetProduct || hasNullNumber) {
    result.number = 'V625/0000-0012311';
  }

  return result;
};

const setupCleanMocks = async (page: Page) => {
  await page.route('**/*', async (route) => {
    const type = route.request().resourceType();
    if (type !== 'fetch' && type !== 'xhr') {
      return route.fallback();
    }

    const url = route.request().url();

    // 1. Пустой список действующих заявок
    if (url.includes('/v1/earlyRepayment/getOrderList')) {
      return route.fulfill({
        status: 200,
        json: { metadata: {}, data: { orders: [] } },
      });
    }

    // 2. Пустой список требований
    if (url.includes('/v1/prod-processor/requirements/list')) {
      return route.fulfill({
        status: 200,
        json: { metadata: {}, data: { requirements: [] } },
      });
    }

    // 3. Успешный ответ на отправку заявки при клике на "Выполнить"
    if (url.includes('/v1/earlyRepayment/') && !url.includes('plan-operation')) {
      return route.fulfill({
        status: 200,
        json: { metadata: {}, data: { applicationId: 'test-app-id-123' } },
      });
    }

    // 4. Остальные запросы пропускаем в WireMock, но жестко патчем даты и number
    const response = await route.fetch();
    const rawText = await response.text();

    try {
      let json = JSON.parse(rawText);

      if (url.includes('/v1/prodProfile/getLoanDetails') && json?.data?.loanDetail) {
        json = {
          ...json,
          data: {
            ...json.data,
            loanDetail: {
              ...json.data.loanDetail,
              openDate: '2023-01-05',
              expireDate: '2028-11-29',
              planningPaymentDate: '2027-01-15',
              endPaymentDate: '2028-11-29',
              finalPaymentDate: '2028-11-29',
              lastPaymentDate: '2026-12-05',
            },
          },
        };
      }

      json = patchJsonRecursively(json);
      await route.fulfill({ response, json });
    } catch {
      await route.fulfill({ response, body: rawText });
    }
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
