import { expect, type Page, test } from '@playwright/test';

const DEFAULT_PRODUCT_URL =
  '/?page=retailLoanProduct&ClientId=1086338415&retailLoanProductId=30a415bb-a63d-4de7-b410-57d80654e0e0';
const OPERATION_NAME = 'Регистрация ЧДП/ПДП';

// Находит первый <input> сразу после заголовка поля (работает, даже если нет тега <label>)
const getInputByTitle = (page: Page, title: string) =>
  page.locator(`//*[normalize-space()="${title}"]/following::input[1]`);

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
    await expect(getInputByTitle(page, 'Дата досрочного погашения')).toBeVisible();
    await expect(getInputByTitle(page, 'Основание операции')).toBeVisible();
    await expect(getInputByTitle(page, 'Общая сумма досрочного погашения')).toBeVisible();

    await expect(page.getByText('Выполнить', { exact: true })).toBeDisabled();
  });

  test('показывает ошибку валидации при вводе некорректной даты ДП', async ({ page }) => {
    const dateInput = getInputByTitle(page, 'Дата досрочного погашения');
    await dateInput.fill('01.01.2020');
    await dateInput.blur();

    await expect(page.getByText('Операция не может быть исполнена')).toBeVisible();
  });

  test('успешно заполняет форму и регистрирует ЧДП/ПДП со счета регистра', async ({ page }) => {
    // 1. Заполняем основные параметры
    await getInputByTitle(page, 'Дата досрочного погашения').fill('25.06.2023');
    await getInputByTitle(page, 'Основание операции').fill('Заявление клиента');
    await getInputByTitle(page, 'Общая сумма досрочного погашения').fill('1000');

    // 2. Выбираем рублевый регистр в таблице
    await page.getByRole('row', { name: /47422_FL_Loan_Correction/i }).click();

    // 3. Нажимаем кнопку выполнения
    const submitButton = page.getByText('Выполнить', { exact: true });
    await expect(submitButton).toBeEnabled();
    await submitButton.click();

    // 4. Проверяем возврат на карточку кредитного продукта
    await expect(page.getByText('Информация о продукте')).toBeVisible();
  });
});
