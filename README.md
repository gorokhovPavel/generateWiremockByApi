import { expect, test } from '@playwright/test';

const DEFAULT_PRODUCT_URL =
  '/?page=retailLoanProduct&ClientId=1086338415&retailLoanProductId=30a415bb-a63d-4de7-b410-57d80654e0e0';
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
    await page.getByRole('button', { name: 'Отменить' }).click();

    await expect(page.getByText('Информация о продукте')).toBeVisible();
  });

  test('отображает основные параметры и блокирует выполнение при пустой форме', async ({ page }) => {
    await expect(page.getByLabel('Дата досрочного погашения')).toBeVisible();
    await expect(page.getByLabel('Основание операции')).toBeVisible();
    await expect(page.getByLabel('Общая сумма досрочного погашения')).toBeVisible();

    await expect(page.getByRole('button', { name: 'Выполнить' })).toBeDisabled();
  });

  test('показывает ошибку валидации при вводе некорректной даты ДП', async ({ page }) => {
    const dateInput = page.getByLabel('Дата досрочного погашения');
    await dateInput.fill('01.01.2020');
    await dateInput.blur();

    await expect(page.getByText('Операция не может быть исполнена')).toBeVisible();
  });

  test('успешно заполняет форму и регистрирует ЧДП/ПДП со счета регистра', async ({ page }) => {
    // 1. Заполняем основные параметры
    await page.getByLabel('Дата досрочного погашения').fill('25.06.2023');
    await page.getByLabel('Основание операции').fill('Заявление клиента');
    await page.getByLabel('Общая сумма досрочного погашения').fill('1000');

    // 2. Выбираем рублевый регистр в таблице (из твоего скрина: 47422_FL_Loan_Correction, 767 790.68 RUB)
    await page.getByRole('row', { name: /47422_FL_Loan_Correction/i }).click();

    // 3. Нажимаем кнопку выполнения
    const submitButton = page.getByRole('button', { name: 'Выполнить' });
    await expect(submitButton).toBeEnabled();
    await submitButton.click();

    // 4. Проверяем возврат на карточку кредитного продукта
    await expect(page.getByText('Информация о продукте')).toBeVisible();
  });
});
