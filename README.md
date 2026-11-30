⁸¹# Генератор WireMock-моков из OpenAPI/Swagger

Скрипт читает `schema.yaml` и генерирует stub-файлы для WireMock: папки `mappings/` и `__files/`.  
При повторном запуске работает инкрементально — добавляет новые эндпоинты, обновляет изменившиеся, удаляет удалённые.

---

## Подключение к проекту

### 1. Скопировать скрипт

Скопируйте файл `wiremock/generate-wiremock.js` в любую папку вашего проекта.  
Рекомендуется класть его рядом с `schema.yaml` — например, в `wiremock/`.

```
your-project/
└── wiremock/
    ├── generate-wiremock.js   ← скрипт
    └── schema.yaml            ← ваша OpenAPI/Swagger спецификация
```

### 2. Установить зависимости

Если в проекте ещё нет нужных пакетов — выполните в корне проекта:

```bash
npm install @apidevtools/swagger-parser fs-extra
```

### 3. Добавить npm-скрипт (опционально)

Выполните в корне проекта:

```bash
npm pkg set scripts.wiremock:generate="node wiremock/generate-wiremock.js"
```

Или вручную добавьте в `package.json` в блок `"scripts"`:

```json
"wiremock:generate": "node wiremock/generate-wiremock.js"
```

### 4. Подготовить схему

Положите файл `schema.yaml` (OpenAPI 3.x или Swagger 2.x) в ту же папку, что и скрипт.

---

## Запуск

```bash
# Через npm-скрипт
npm run wiremock:generate

# Или напрямую
node wiremock/generate-wiremock.js
```

После выполнения рядом со скриптом появятся:

```
wiremock/
├── generate-wiremock.js
├── schema.yaml
├── mappings/       ← stub-маппинги (по одному файлу на эндпоинт)
└── __files/        ← тела ответов в JSON
```

---

## Нестандартные пути

Скрипт принимает два опциональных аргумента:

```bash
node generate-wiremock.js [папка-со-schema.yaml] [папка-вывода]
```

Пример — схема в корне проекта, вывод в отдельную папку:

```bash
node wiremock/generate-wiremock.js . ./wiremock-output
```

---

## Поведение при повторном запуске

| Ситуация | Действие |
|---|---|
| Папка `mappings/` пуста или отсутствует | Полная генерация |
| Маппинги уже есть, схема не изменилась | Ничего не меняется |
| В схеме появился новый эндпоинт | Добавляется новый маппинг |
| Эндпоинт изменился (статус, тело ответа) | Маппинг перезаписывается |
| Эндпоинт удалён из схемы | Маппинг и файл тела удаляются |

//

/* eslint-disable import/no-internal-modules */
/* Точечные импорты нужны для нарезки на чанки, чтобы бандлер не склеивал все виджеты операций через общий index.ts */

import { lazyView } from '~/shared/ui/LazyView';

// — Retail Loan Product Operations —
export const EarlyRepaymentModal = lazyView(() =>
  import('~/widgets/retail-loan-product/operations/early-repayment').then(
    (m) => m.EarlyRepaymentModal
  )
);

export const MilitaryMortgageTermAdjustmentDrawer = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/military-mortgage-term-adjustment'
  ).then((m) => m.MilitaryMortgageTermAdjustmentDrawer)
);

export const MsfoSpecificationArrangementDefinitionDrawer = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/msfo-specification-arrangement-definition'
  ).then((m) => m.MsfoSpecificationArrangementDefinitionDrawer)
);

export const NisRatesAdjustmentDrawer = lazyView(() =>
  import('~/widgets/retail-loan-product/operations/nis-rates-adjustment').then(
    (m) => m.NisRatesAdjustmentDrawer
  )
);

export const RetailLoanProductAdjustmentOperationsModal = lazyView(() =>
  import('~/widgets/retail-loan-product/operations/adjustment-operations').then(
    (m) => m.RetailLoanProductAdjustmentOperationsModal
  )
);

export const RetailLoanProductCallCalculatingDepreciationModal = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/call-calculating-depreciation'
  ).then((m) => m.RetailLoanProductCallCalculatingDepreciationModal)
);

export const RetailLoanProductCloseInstructionModal = lazyView(() =>
  import('~/widgets/retail-loan-product/operations/close-instruction').then(
    (m) => m.RetailLoanProductCloseInstructionModal
  )
);

export const RetailLoanProductDebtAccountingModal = lazyView(() =>
  import('~/widgets/retail-loan-product/operations/debt-accounting').then(
    (m) => m.RetailLoanProductDebtAccountingModal
  )
);

export const RetailLoanProductDeviationsReviewModal = lazyView(() =>
  import('~/widgets/retail-loan-product/operations/deviations-review').then(
    (m) => m.RetailLoanProductDeviationsReviewModal
  )
);

export const RetailLoanProductEarlyPaymentHolidaysTerminationModal = lazyView(
  () =>
    import(
      '~/widgets/retail-loan-product/operations/early-payment-holidays-termination'
    ).then((m) => m.RetailLoanProductEarlyPaymentHolidaysTerminationModal)
);

export const RetailLoanProductHolidaysConnectionDrawer = lazyView(() =>
  import('~/widgets/retail-loan-product/operations/holidays-connection').then(
    (m) => m.RetailLoanProductHolidaysConnectionDrawer
  )
);

export const RetailLoanProductLockFlagChangingModal = lazyView(() =>
  import('~/widgets/retail-loan-product/operations/lock-flag-changing').then(
    (m) => m.RetailLoanProductLockFlagChangingModal
  )
);

export const RetailLoanProductManualHolidaysProlongationModal = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/manual-holidays-prolongation'
  ).then((m) => m.RetailLoanProductManualHolidaysProlongationModal)
);

export const RetailLoanProductMsfoSpecificationArrangementAdjustmentDrawer =
  lazyView(() =>
    import(
      '~/widgets/retail-loan-product/operations/msfo-specification-arrangement-adjustment'
    ).then((m) => m.RetailLoanProductMsfoSpecificationArrangementAdjustmentDrawer)
  );

export const RetailLoanProductPaymentScheduleRecalculationModal = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/payment-schedule-recalculation'
  ).then((m) => m.RetailLoanProductPaymentScheduleRecalculationModal)
);

export const RetailLoanProductSecurityAgreementOffbalanceClosureModal =
  lazyView(() =>
    import(
      '~/widgets/retail-loan-product/operations/security-agreement-offbalance-closure'
    ).then((m) => m.RetailLoanProductSecurityAgreementOffbalanceClosureModal)
  );

export const RetailLoanProductSecurityAgreementOffsystemClosureModal =
  lazyView(() =>
    import(
      '~/widgets/retail-loan-product/operations/security-agreement-offsystem-closure'
    ).then((m) => m.RetailLoanProductSecurityAgreementOffsystemClosureModal)
  );

export const RetailLoanProductSecurityAgreementOffsystemRegistrationModal =
  lazyView(() =>
    import(
      '~/widgets/retail-loan-product/operations/security-agreement-offsystem-registration'
    ).then(
      (m) => m.RetailLoanProductSecurityAgreementOffsystemRegistrationModal
    )
  );

export const RetailLoanProductTakingOverdueDebtModal = lazyView(() =>
  import('~/widgets/retail-loan-product/operations/taking-overdue-debt').then(
    (m) => m.RetailLoanProductTakingOverdueDebtModal
  )
);

export const SecurityAgreementActivationModal = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/security-agreement-activation'
  ).then((m) => m.SecurityAgreementActivationModal)
);

export const SecurityAgreementAdjustmentDrawer = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/security-agreement-adjustment'
  ).then((m) => m.SecurityAgreementAdjustmentDrawer)
);

export const SecurityAgreementOffBalanceRegistrationDrawer = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/security-agreement-offbalance-registration'
  ).then((m) => m.SecurityAgreementOffBalanceRegistrationDrawer)
);

export const SecurityAgreementOffBalanceRemovalDrawer = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/security-agreement-offbalance-removal'
  ).then((m) => m.SecurityAgreementOffBalanceRemovalDrawer)
);

export const SecurityAgreementPledgeCollateralAdjustmentDrawer = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/security-agreement-pledge-collateral-adjustment'
  ).then((m) => m.SecurityAgreementPledgeCollateralAdjustmentDrawer)
);

export const SettlementDepreciationVariancesDrawer = lazyView(() =>
  import(
    '~/widgets/retail-loan-product/operations/settlement-depreciation-variances'
  ).then((m) => m.SettlementDepreciationVariancesDrawer)
);

export const ArrangementsAdjustmentDrawer = lazyView(() =>
  import('../../../operations/arrangements-adjustment').then(
    (m) => m.ArrangementsAdjustmentDrawer
  )
);

