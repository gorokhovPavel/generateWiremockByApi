// [Оставь свои оригинальные импорты из верхней части файла:
//  createEffect, createStore, createEvent, Domain, Effect,
//  DetailDataResponse, attachGetRetailLoanProductDetailsFx,
//  attachGetPlanOperationsFx, assertDefined, ensureDefined и т.д.]

export const attachDetailsPlanOperationsForCreditStructureFx = ({
  domain,
  $userId,
  $clientId,
}: Params) => {
  // Создаем стор и аттачи ОДИН РАЗ на уровне фабрики (через domain), а не внутри createEffect
  const $targetProductId = domain.createStore<string | null>(null);
  const targetProductIdChanged = domain.createEvent<string | null>();
  $targetProductId.on(targetProductIdChanged, (_, id) => id);

  const getRetailLoanProductDetailsFx = attachGetRetailLoanProductDetailsFx({
    domain,
    $userId,
    $clientId,
    $productId: $targetProductId,
  });

  const getPlanOperationsFx = attachGetPlanOperationsFx({
    domain,
    $userId,
    $clientId,
    $productId: $targetProductId,
  });

  const loadSingleProductBundle = async (productId: string) => {
    targetProductIdChanged(productId);

    const [detailsResult, planOperationsResult] = await Promise.allSettled([
      getRetailLoanProductDetailsFx(),
      getPlanOperationsFx(),
    ]);

    return {
      details: detailsResult.status === 'fulfilled' ? detailsResult.value : null,
      planOperations: planOperationsResult.status === 'fulfilled' ? planOperationsResult.value : [],
    };
  };

  return domain.createEffect(async (productDetails: DetailDataResponse | null) => {
    assertDefined(productDetails, 'productDetails');
    const rootProductId = ensureDefined(productDetails.lockInfo?.productId, 'productId');

    const rootBundle = await loadSingleProductBundle(rootProductId);

    // [Подставь свое оригинальное получение списка ID траншей из productDetails]
    const trancheIds: string[] = productDetails.linkedProductIds ?? [];
    const tranches = [];

    for (const trancheId of trancheIds) {
      const trancheBundle = await loadSingleProductBundle(trancheId);
      tranches.push(trancheBundle);
    }

    return {
      ...rootBundle,
      tranches,
    };
  });
};

//

// [Импортируй свой оригинальный тип строки таблицы ставок вместо InterestRateRow]

export const upsertInterestRate = <T extends { id: string }>(
  rates: T[],
  payload: Omit<T, 'id'>,
  editingId: string | null,
): T[] => {
  if (editingId) {
    return rates.map((rate) => (rate.id === editingId ? ({ ...payload, id: editingId } as T) : rate));
  }

  return [...rates, { ...payload, id: crypto.randomUUID() } as T];
};

export const removeInterestRate = <T extends { id: string }>(
  rates: T[],
  targetId: string,
): T[] => rates.filter((rate) => rate.id !== targetId);


//

// [Импортируй свои оригинальные типы LoanProductDetails, FormValues, TabItem]

export const mapCreditStructureToTabs = (
  rootLoan: any,
  tranches: any[],
) => {
  if (!tranches?.length) {
    return [{ id: rootLoan.id, title: rootLoan.number ?? 'Основной договор' }];
  }

  return tranches.map((tranche, index) => ({
    id: tranche.id,
    title: tranche.number ?? `Транш ${index + 1}`,
  }));
};

export const mapLoanDetailsToFormValues = (loan?: any) => ({
  // [Подставь свои точные имена полей формы из оригинального маппинга в model.ts]
  amount: loan?.amount ?? '',
  currency: loan?.currency ?? 'RUB',
  startDate: loan?.startDate ?? '',
  endDate: loan?.endDate ?? '',
  accrualPeriodicity: loan?.accrualPeriodicity ?? '',
  repaymentType: loan?.repaymentType ?? '',
  dayCountConvention: loan?.dayCountConvention ?? '',
});


//

import { Domain, sample } from 'effector';

export interface TrancheCacheEntry<TFormValues = any, TRate = any, TSchedule = any> {
  formValues: TFormValues;
  isExcluded: boolean;
  rates: TRate[];
  scheduleResult: TSchedule | null;
}

export const tranchesStateModelFactory = ({ domain }: { domain: Domain }) => {
  const $activeTabId = domain.createStore<string>('');
  const $tranchesCache = domain.createStore<Record<string, TrancheCacheEntry>>({});

  const trancheTabChanged = domain.createEvent<string>();
  const trancheStateSaved = domain.createEvent<{
    tabId: string;
    patch: Partial<TrancheCacheEntry>;
  }>();
  const trancheCacheCleared = domain.createEvent<string>();
  const allTranchesReset = domain.createEvent();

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

import { combine, Domain, sample } from 'effector';
// [Оставь свои оригинальные импорты:
//  attachFindPaymentsScheduleInitialPlanFx,
//  attachFindAggregatePaymentsScheduleInitialPlanFx]

export const scheduleCalculationModelFactory = ({
  domain,
  // [Оставь те же входные параметры, которые передавались в твои attachFind...Fx в model.ts,
  //  например: $userId, $clientId и т.д.]
}: {
  domain: Domain;
  // [Твои типы параметров]
}) => {
  // Создаем аттачи ВНУТРИ модели, как было у тебя в оригинале
  const findPaymentsScheduleInitialPlanFx = attachFindPaymentsScheduleInitialPlanFx({
    domain,
    // [Твои оригинальные аргументы]
  });

  const findAggregatePaymentsScheduleInitialPlanFx = attachFindAggregatePaymentsScheduleInitialPlanFx({
    domain,
    // [Твои оригинальные аргументы]
  });

  const $scheduleResult = domain.createStore<any>(null);

  const singleScheduleRequested = domain.createEvent<any>();
  const aggregateScheduleRequested = domain.createEvent<any>();
  const scheduleResultRestored = domain.createEvent<any>();
  const scheduleResultReset = domain.createEvent();

  // Общий индикатор загрузки для простого и агрегированного расчетов
  const $isCalculating = combine(
    findPaymentsScheduleInitialPlanFx.pending,
    findAggregatePaymentsScheduleInitialPlanFx.pending,
    (isSinglePending, isAggregatePending) => isSinglePending || isAggregatePending,
  );

  sample({
    clock: singleScheduleRequested,
    target: findPaymentsScheduleInitialPlanFx,
  });

  sample({
    clock: aggregateScheduleRequested,
    target: findAggregatePaymentsScheduleInitialPlanFx,
  });

  // Сохраняем результат от обоих эффектов
  $scheduleResult
    .on(
      [
        findPaymentsScheduleInitialPlanFx.doneData,
        findAggregatePaymentsScheduleInitialPlanFx.doneData,
      ],
      (_, result) => result,
    )
    .on(scheduleResultRestored, (_, cachedResult) => cachedResult)
    .reset(scheduleResultReset);

  return {
    $scheduleResult,
    $isCalculating,
    singleScheduleRequested,
    aggregateScheduleRequested,
    scheduleResultRestored,
    scheduleResultReset,
  };
};

//

// [Оставь свои оригинальные импорты и входные параметры фабрики interestRatesModelFactory]
import { upsertInterestRate, removeInterestRate } from '../lib/interestRateHelpers';

export const interestRatesModelFactory = ({
  domain,
  // [Оставь остальные твои оригинальные входные параметры, если они были]
}: Params) => {
  const $rates = domain.createStore<any[]>([]);
  const $editingRateId = domain.createStore<string | null>(null);
  const $isRowFormOpen = domain.createStore<boolean>(false);

  const rateFormOpened = domain.createEvent<string | null>();
  const rateFormClosed = domain.createEvent();
  const rateSubmitted = domain.createEvent<any>();
  const rateDeleted = domain.createEvent<string>();
  const ratesReplaced = domain.createEvent<any[]>();
  const ratesReset = domain.createEvent();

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

// [Оставь всю свою верхнюю шапку импортов и оригинальный интерфейс входных параметров
//  retailLoanProductPaymentScheduleModelingPageModelFactory]
import { combine, sample } from 'effector';
import { createGate } from 'effector-react';
import { attachDetailsPlanOperationsForCreditStructureFx } from './attachDetailsPlanOperationsForCreditStructureFx';
import { interestRatesModelFactory } from './interestRates';
import { tranchesStateModelFactory } from './tranchesStateModel';
import { scheduleCalculationModelFactory } from './scheduleCalculationModel';
import { mapCreditStructureToTabs, mapLoanDetailsToFormValues } from './lib/trancheMappers';

export const retailLoanProductPaymentScheduleModelingPageModelFactory = (
  params: RetailLoanProductPaymentScheduleModelingPageModelParams,
) => {
  const {
    domain,
    operationModel,
    // [Оставь все остальные твои оригинальные входные параметры из params]
  } = params;

  const PageGate = createGate<any>();

  // Инициализация подмоделей только через domain и твои родные параметры
  const interestRatesModel = interestRatesModelFactory({ domain });
  const tranchesModel = tranchesStateModelFactory({ domain });
  const calculationModel = scheduleCalculationModelFactory({
    domain,
    // [Передай те же аргументы из params, что шли в твои attachFind...Fx]
  });

  const detailsPlanOperationsFx = attachDetailsPlanOperationsForCreditStructureFx({
    domain,
    // [Передай те же аргументы из params, что шли в attachDetailsPlanOperationsForCreditStructureFx]
  });

  const $creditStructure = domain.createStore<{ root: any; tranches: any[] }>({
    root: null,
    tranches: [],
  });
  const $trancheTabs = domain.createStore<any[]>([]);
  const $formValues = domain.createStore<any>(mapLoanDetailsToFormValues(null));
  const $isExcludedFromCalculation = domain.createStore<boolean>(false);

  const formFieldChanged = domain.createEvent<any>();
  const excludeFromCalculationToggled = domain.createEvent<boolean>();
  const formResetClicked = domain.createEvent();
  const submitClicked = domain.createEvent();

  // Синхронизация лоадера с твоей operationModel (теперь учитывает оба расчета)
  operationModel.$isOperationPending.on(
    calculationModel.$isCalculating,
    (_, isCalculating) => isCalculating,
  );

  // 1. Загрузка структуры КД при открытии гейта
  sample({
    clock: PageGate.open,
    target: detailsPlanOperationsFx,
  });

  $creditStructure.on(detailsPlanOperationsFx.doneData, (_, { details, tranches }) => ({
    root: details,
    tranches,
  }));

  // 2. Формирование табов
  sample({
    clock: detailsPlanOperationsFx.doneData,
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

  // 4. Автосохранение состояния текущего таба в кеш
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

  // 5. Восстановление состояния при переключении таба
  sample({
    clock: tranchesModel.trancheTabChanged,
    source: { cache: tranchesModel.$tranchesCache, structure: $creditStructure },
    fn: ({ cache, structure }, tabId) => {
      const cached = cache[tabId];
      if (cached) {
        return cached;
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

  // 6. Сброс активного таба к исходным данным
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
    formFieldChanged,
    excludeFromCalculationToggled,
    formResetClicked,
    submitClicked,
  };
};
