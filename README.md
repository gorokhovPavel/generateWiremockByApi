// Новый файл: types.ts (рядом с model.ts)

export interface TrancheTabItem {
  id: string;
  title: string;
}

export interface PaymentScheduleFormValues {
  amount: string;
  currency: string;
  startDate: string;
  endDate: string;
  accrualPeriodicity: string;
  repaymentType: string;
  dayCountConvention: string;
}

export interface InterestRateRow {
  id: string;
  startDate: string;
  rate: string;
  // добавь остальные поля твоей таблицы ставок
}

export interface LoanProductDetails {
  id: string;
  number?: string;
  isParent?: boolean;
  amount?: string;
  currency?: string;
  startDate?: string;
  endDate?: string;
  accrualPeriodicity?: string;
  repaymentType?: string;
  dayCountConvention?: string;
  interestRates?: InterestRateRow[];
}

export interface CreditStructurePayload {
  loanProductId: string;
  isParentLoanProduct: boolean;
}

export interface CreditStructureDetails {
  details: LoanProductDetails;
  tranches: LoanProductDetails[];
  plannedOperations: unknown[]; // замени на твой тип плановой операции
}

export interface TrancheCacheEntry {
  formValues: PaymentScheduleFormValues;
  isExcluded: boolean;
  rates: InterestRateRow[];
  scheduleResult: unknown | null; // замени на твой тип результата графика
}

export type PaymentScheduleResult = unknown; // замени на реальный тип ответа расчета графика

export interface CalculationRequestPayload {
  isAggregate: boolean;
  params: unknown; // замени на тип параметров запроса расчета
}

//

// Все верхние импорты (DetailDataResponse, attachGetRetailLoanProductDetailsFx,
// attachGetPlanOperationsFx, assertDefined, ensureDefined и т.д.) ОСТАВЛЯЕМ КАК БЫЛО В ТВОЕМ ФАЙЛЕ!

export const attachDetailsPlanOperationsForCreditStructureFx = ({
  $userId,
  $clientId,
}: Params): Effect<DetailDataResponse | null, ProductWithDetailsAndOperations> => {
  // 1. Создаем стор и аттачи ОДИН РАЗ на уровне фабрики, а не внутри createEffect
  const $currentProductId = createStore<string | null>(null);
  const setTargetProductId = createEvent<string | null>();
  $currentProductId.on(setTargetProductId, (_, id) => id);

  const loadDetailsFx = attachGetRetailLoanProductDetailsFx({
    $userId,
    $clientId,
    $productId: $currentProductId,
  });

  const loadPlanOperationsFx = attachGetPlanOperationsFx({
    $userId,
    $clientId,
    $productId: $currentProductId,
  });

  // Хелпер для последовательного или одиночного получения пары (детали + операции)
  const fetchProductBundle = async (targetId: string) => {
    setTargetProductId(targetId);

    const [detailsRes, operationsRes] = await Promise.allSettled([
      loadDetailsFx(),
      loadPlanOperationsFx(),
    ]);

    return {
      details: detailsRes.status === 'fulfilled' ? detailsRes.value : null,
      planOperations: operationsRes.status === 'fulfilled' ? operationsRes.value : [],
    };
  };

  return createEffect(async (productDetails: DetailDataResponse | null) => {
    assertDefined(productDetails, 'productDetails');
    const rootProductId = ensureDefined(productDetails.lockInfo?.productId, 'productId');

    // Загружаем основной продукт
    const rootBundle = await fetchProductBundle(rootProductId);

    // Если есть связанные транши (подставь свое поле списка ID траншей из productDetails)
    const trancheIds: string[] = productDetails.linkedProductIds ?? [];
    const tranches = [];

    for (const trancheId of trancheIds) {
      const trancheBundle = await fetchProductBundle(trancheId);
      tranches.push(trancheBundle);
    }

    return {
      ...rootBundle,
      tranches,
    };
  });
};

//

import { createEffect } from 'effector';
import {
  findLoanProductDetailsFx,
  findLoanProductsFx,
  findPlannedOperationsFx,
} from '@/shared/api/loanProducts'; // проверь путь до твоих базовых эффектов
import type { CreditStructurePayload, CreditStructureDetails } from './types';

export const attachDetailsPlanOperationsForCreditStructureFx = createEffect<
  CreditStructurePayload,
  CreditStructureDetails
>(async ({ loanProductId, isParentLoanProduct }) => {
  const [detailsResult, tranchesResult, plannedOpsResult] = await Promise.allSettled([
    findLoanProductDetailsFx({ loanProductId }),
    isParentLoanProduct ? findLoanProductsFx({ parentId: loanProductId }) : Promise.resolve([]),
    findPlannedOperationsFx({ loanProductId }),
  ]);

  if (detailsResult.status === 'rejected') {
    throw detailsResult.reason;
  }

  return {
    details: detailsResult.value,
    tranches: tranchesResult.status === 'fulfilled' ? tranchesResult.value : [],
    plannedOperations: plannedOpsResult.status === 'fulfilled' ? plannedOpsResult.value : [],
  };
});

//

import type { LoanProductDetails, TrancheTabItem, PaymentScheduleFormValues } from '../types';

export const mapCreditStructureToTabs = (
  rootLoan: LoanProductDetails,
  tranches: LoanProductDetails[],
): TrancheTabItem[] => {
  if (!tranches.length) {
    return [{ id: rootLoan.id, title: rootLoan.number ?? 'Основной договор' }];
  }

  return tranches.map((tranche, index) => ({
    id: tranche.id,
    title: tranche.number ?? `Транш ${index + 1}`,
  }));
};

export const mapLoanDetailsToFormValues = (
  loan?: LoanProductDetails | null,
): PaymentScheduleFormValues => ({
  amount: loan?.amount ?? '',
  currency: loan?.currency ?? 'RUB',
  startDate: loan?.startDate ?? '',
  endDate: loan?.endDate ?? '',
  accrualPeriodicity: loan?.accrualPeriodicity ?? '',
  repaymentType: loan?.repaymentType ?? '',
  dayCountConvention: loan?.dayCountConvention ?? '',
});

//

import type { InterestRateRow } from '../types';

export const upsertInterestRate = (
  rates: InterestRateRow[],
  payload: Omit<InterestRateRow, 'id'>,
  editingId: string | null,
): InterestRateRow[] => {
  if (editingId) {
    return rates.map((rate) => (rate.id === editingId ? { ...payload, id: editingId } : rate));
  }

  return [...rates, { ...payload, id: crypto.randomUUID() }];
};

export const removeInterestRate = (
  rates: InterestRateRow[],
  targetId: string,
): InterestRateRow[] => rates.filter((rate) => rate.id !== targetId);

//

import { createEvent, createStore, sample } from 'effector';
import type { TrancheCacheEntry } from '../types';

export const tranchesStateModelFactory = () => {
  const $activeTabId = createStore<string>('');
  const $tranchesCache = createStore<Record<string, TrancheCacheEntry>>({});

  const trancheTabChanged = createEvent<string>();
  const trancheStateSaved = createEvent<{ tabId: string; patch: Partial<TrancheCacheEntry> }>();
  const trancheCacheCleared = createEvent<string>();
  const allTranchesReset = createEvent();

  $activeTabId.on(trancheTabChanged, (_, nextTabId) => nextTabId).reset(allTranchesReset);

  $tranchesCache
    .on(trancheStateSaved, (cache, { tabId, patch }) => ({
      ...cache,
      [tabId]: {
        ...cache[tabId],
        ...patch,
      },
    }))
    .on(trancheCacheCleared, (cache, tabId) => {
      const nextCache = { ...cache };
      delete nextCache[tabId];
      return nextCache;
    })
    .reset(allTranchesReset);

  const $activeTrancheCache = sample({
    source: { cache: $tranchesCache, activeTabId: $activeTabId },
    fn: ({ cache, activeTabId }) => cache[activeTabId] ?? null,
  });

  return {
    $activeTabId,
    $tranchesCache,
    $activeTrancheCache,
    trancheTabChanged,
    trancheStateSaved,
    trancheCacheCleared,
    allTranchesReset,
  };
};

//

import { combine, createEvent, createStore, sample } from 'effector';
import {
  findPaymentsScheduleInitialPlanFx,
  findAggregatePaymentsScheduleInitialPlanFx,
} from '../api';
import type { PaymentScheduleResult, CalculationRequestPayload } from '../types';

export const scheduleCalculationModelFactory = () => {
  const $scheduleResult = createStore<PaymentScheduleResult | null>(null);

  const calculateTriggered = createEvent<CalculationRequestPayload>();
  const scheduleResultRestored = createEvent<PaymentScheduleResult | null>();
  const scheduleResultReset = createEvent();

  const $isCalculating = combine(
    findPaymentsScheduleInitialPlanFx.pending,
    findAggregatePaymentsScheduleInitialPlanFx.pending,
    (isSinglePending, isAggregatePending) => isSinglePending || isAggregatePending,
  );

  sample({
    clock: calculateTriggered,
    filter: ({ isAggregate }) => !isAggregate,
    fn: ({ params }) => params,
    target: findPaymentsScheduleInitialPlanFx,
  });

  sample({
    clock: calculateTriggered,
    filter: ({ isAggregate }) => isAggregate,
    fn: ({ params }) => params,
    target: findAggregatePaymentsScheduleInitialPlanFx,
  });

  $scheduleResult
    .on(
      [findPaymentsScheduleInitialPlanFx.doneData, findAggregatePaymentsScheduleInitialPlanFx.doneData],
      (_, result) => result,
    )
    .on(scheduleResultRestored, (_, cachedResult) => cachedResult)
    .reset(scheduleResultReset);

  return {
    $scheduleResult,
    $isCalculating,
    calculateTriggered,
    scheduleResultRestored,
    scheduleResultReset,
  };
};

//

import { createEvent, createStore } from 'effector';
import { upsertInterestRate, removeInterestRate } from '../lib/interestRateHelpers';
import type { InterestRateRow } from '../types';

export const interestRatesModelFactory = () => {
  const $rates = createStore<InterestRateRow[]>([]);
  const $editingRateId = createStore<string | null>(null);
  const $isRowFormOpen = createStore<boolean>(false);

  const rateFormOpened = createEvent<string | null>();
  const rateFormClosed = createEvent();
  const rateSubmitted = createEvent<Omit<InterestRateRow, 'id'>>();
  const rateDeleted = createEvent<string>();
  const ratesReplaced = createEvent<InterestRateRow[]>();
  const ratesReset = createEvent();

  $isRowFormOpen
    .on(rateFormOpened, () => true)
    .on([rateFormClosed, rateSubmitted], () => false)
    .reset(ratesReset);

  $editingRateId
    .on(rateFormOpened, (_, id) => id)
    .on([rateFormClosed, rateSubmitted], () => null)
    .reset(ratesReset);

  $rates
    .on(rateSubmitted, (rates, payload) =>
      upsertInterestRate(rates, payload, $editingRateId.getState()),
    )
    .on(rateDeleted, (rates, id) => removeInterestRate(rates, id))
    .on(ratesReplaced, (_, nextRates) => nextRates)
    .reset(ratesReset);

  return {
    $rates,
    $editingRateId,
    $isRowFormOpen,
    rateFormOpened,
    rateFormClosed,
    rateSubmitted,
    rateDeleted,
    ratesReplaced,
    ratesReset,
  };
};

//

import { combine, createEvent, createStore, sample } from 'effector';
import { createGate } from 'effector-react';
import { attachDetailsPlanOperationsForCreditStructureFx } from './attachDetailsPlanOperationsForCreditStructureFx';
import { interestRatesModelFactory } from './interestRates';
import { tranchesStateModelFactory } from './tranchesStateModel';
import { scheduleCalculationModelFactory } from './scheduleCalculationModel';
import { mapCreditStructureToTabs, mapLoanDetailsToFormValues } from './lib/trancheMappers';
import type { LoanProductDetails, PaymentScheduleFormValues, TrancheTabItem } from './types';

export const retailLoanProductPaymentScheduleModelingPageModelFactory = () => {
  const PageGate = createGate<{ loanProductId: string; isParentLoanProduct: boolean }>();

  const interestRatesModel = interestRatesModelFactory();
  const tranchesModel = tranchesStateModelFactory();
  const calculationModel = scheduleCalculationModelFactory();

  const $creditStructure = createStore<{
    root: LoanProductDetails | null;
    tranches: LoanProductDetails[];
  }>({ root: null, tranches: [] });

  const $trancheTabs = createStore<TrancheTabItem[]>([]);
  const $formValues = createStore<PaymentScheduleFormValues>(mapLoanDetailsToFormValues(null));
  const $isExcludedFromCalculation = createStore<boolean>(false);

  const formFieldChanged = createEvent<Partial<PaymentScheduleFormValues>>();
  const excludeFromCalculationToggled = createEvent<boolean>();
  const formResetClicked = createEvent();
  const submitClicked = createEvent();

  const $isFormVisible = combine(
    $creditStructure,
    PageGate.state,
    ({ root }, { isParentLoanProduct }) => Boolean(root) && (isParentLoanProduct || !root?.isParent),
  );

  // 1. Загрузка структуры КД при открытии страницы
  sample({
    clock: PageGate.open,
    target: attachDetailsPlanOperationsForCreditStructureFx,
  });

  $creditStructure.on(
    attachDetailsPlanOperationsForCreditStructureFx.doneData,
    (_, { details, tranches }) => ({ root: details, tranches }),
  );

  // 2. Формирование табов и выбор первого таба
  sample({
    clock: attachDetailsPlanOperationsForCreditStructureFx.doneData,
    fn: ({ details, tranches }) => mapCreditStructureToTabs(details, tranches),
    target: $trancheTabs,
  });

  sample({
    clock: $trancheTabs,
    filter: (tabs) => tabs.length > 0,
    fn: (tabs) => tabs[0].id,
    target: tranchesModel.trancheTabChanged,
  });

  // 3. Обновление полей формы и чекбокса
  $formValues.on(formFieldChanged, (prev, patch) => ({ ...prev, ...patch }));
  $isExcludedFromCalculation.on(excludeFromCalculationToggled, (_, isExcluded) => isExcluded);

  // 4. Автосохранение текущего состояния активного таба в кеш
  sample({
    clock: [
      $formValues,
      $isExcludedFromCalculation,
      interestRatesModel.$rates,
      calculationModel.$scheduleResult,
    ],
    source: {
      tabId: tranchesModel.$activeTabId,
      formValues: $formValues,
      isExcluded: $isExcludedFromCalculation,
      rates: interestRatesModel.$rates,
      scheduleResult: calculationModel.$scheduleResult,
    },
    filter: ({ tabId }) => Boolean(tabId),
    fn: ({ tabId, formValues, isExcluded, rates, scheduleResult }) => ({
      tabId,
      patch: { formValues, isExcluded, rates, scheduleResult },
    }),
    target: tranchesModel.trancheStateSaved,
  });

  // 5. Восстановление состояния при переключении таба (из кеша или из исходных данных)
  sample({
    clock: tranchesModel.trancheTabChanged,
    source: { cache: tranchesModel.$tranchesCache, structure: $creditStructure },
    fn: ({ cache, structure }, tabId) => {
      const cached = cache[tabId];
      if (cached) {
        return {
          formValues: cached.formValues,
          isExcluded: cached.isExcluded,
          rates: cached.rates,
          scheduleResult: cached.scheduleResult,
        };
      }

      const sourceLoan =
        structure.tranches.find((t) => t.id === tabId) ?? structure.root;

      return {
        formValues: mapLoanDetailsToFormValues(sourceLoan),
        isExcluded: false,
        rates: sourceLoan?.interestRates ?? [],
        scheduleResult: null,
      };
    },
    target: [
      $formValues.prepend((s: any) => s.formValues),
      $isExcludedFromCalculation.prepend((s: any) => s.isExcluded),
      interestRatesModel.ratesReplaced.prepend((s: any) => s.rates),
      calculationModel.scheduleResultRestored.prepend((s: any) => s.scheduleResult),
    ],
  });

  // 6. Сброс активного таба к исходным значениям
  sample({
    clock: formResetClicked,
    source: { tabId: tranchesModel.$activeTabId, structure: $creditStructure },
    fn: ({ tabId, structure }) => {
      const sourceLoan =
        structure.tranches.find((t) => t.id === tabId) ?? structure.root;

      return {
        tabId,
        formValues: mapLoanDetailsToFormValues(sourceLoan),
        rates: sourceLoan?.interestRates ?? [],
      };
    },
    target: [
      tranchesModel.trancheCacheCleared.prepend((s: any) => s.tabId),
      $formValues.prepend((s: any) => s.formValues),
      interestRatesModel.ratesReplaced.prepend((s: any) => s.rates),
      calculationModel.scheduleResultReset,
    ],
  });

  // 7. Очистка при закрытии страницы
  sample({
    clock: PageGate.close,
    target: [
      tranchesModel.allTranchesReset,
      interestRatesModel.ratesReset,
      calculationModel.scheduleResultReset,
    ],
  });

  return {
    PageGate,
    interestRatesModel,
    tranchesModel,
    calculationModel,
    $trancheTabs,
    $formValues,
    $isExcludedFromCalculation,
    $isFormVisible,
    formFieldChanged,
    excludeFromCalculationToggled,
    formResetClicked,
    submitClicked,
  };
};
