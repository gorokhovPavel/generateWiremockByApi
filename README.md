import type { Domain, EventCallable, Store } from 'effector';
import { createEvent, restore, sample } from 'effector';
import { isDefined } from '@vtb-rtll-acrp/shared';

import type { RetailLoanProductPaymentScheduleData } from '~/features/retail-loan-product';

import type { InterestRatesTableRow, OperationFormFields } from '../types';

interface Params {
  domain: Domain;
  $activeTrancheTabItemId: Store<string>;
}

interface SyncTabStateParams<T> {
  domain: Domain;
  clock: Store<T> | EventCallable<T>;
  $activeTrancheTabItemId: Store<string>;
  filter?: (value: T) => boolean;
}

const createTabRecordSync = <T>({
  domain,
  clock,
  $activeTrancheTabItemId,
  filter,
}: SyncTabStateParams<T>) => {
  const setRecord = createEvent<Record<string, T>>({ domain });
  const $record = restore(setRecord, {});

  sample({
    clock,
    source: {
      record: $record,
      activeTabId: $activeTrancheTabItemId,
    },
    filter: ({ activeTabId }, value) =>
      Boolean(activeTabId) && (filter ? filter(value) : true),
    fn: ({ record, activeTabId }, value) => ({
      ...record,
      [activeTabId]: value,
    }),
    target: setRecord,
  });

  return $record;
};

export const createTranchesStateModel = ({
  domain,
  $activeTrancheTabItemId,
}: Params) => {
  const syncRatesTrigger = createEvent<InterestRatesTableRow[]>({ domain });
  const syncFormFieldsTrigger = createEvent<OperationFormFields>({ domain });
  const syncIgnoreForCalculationTrigger = createEvent<boolean>({ domain });
  const syncPaymentScheduleTrigger =
    createEvent<RetailLoanProductPaymentScheduleData | null>({ domain });

  const $ratesByTabId = createTabRecordSync({
    domain,
    clock: syncRatesTrigger,
    $activeTrancheTabItemId,
    filter: isDefined,
  });

  const $formFieldsById = createTabRecordSync({
    domain,
    clock: syncFormFieldsTrigger,
    $activeTrancheTabItemId,
  });

  const $ignoreForCalculationId = createTabRecordSync({
    domain,
    clock: syncIgnoreForCalculationTrigger,
    $activeTrancheTabItemId,
  });

  const $paymentScheduleDataById = createTabRecordSync({
    domain,
    clock: syncPaymentScheduleTrigger,
    $activeTrancheTabItemId,
    filter: isDefined,
  });

  return {
    $ratesByTabId,
    $formFieldsById,
    $ignoreForCalculationId,
    $paymentScheduleDataById,
    syncRatesTrigger,
    syncFormFieldsTrigger,
    syncIgnoreForCalculationTrigger,
    syncPaymentScheduleTrigger,
  };
};


//

import type { Domain, Store } from 'effector';
import { createEvent, createStore, restore, sample } from 'effector';
import { not, or } from 'patronum';
import { isDefined } from '@vtb-rtll-acrp/shared';

import type { DetailDataResponse } from '~/shared/api/types';

import { attachDetailsPlanOperationsForCreditStructureFx } from '../api';
import { getMappedTrancheTabs } from '../lib';
import type { ProductWithDetailsAndOperations } from '../types';

interface Params {
  domain: Domain;
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
  $productDetails: Store<DetailDataResponse | null>;
  $isGateOpen: Store<boolean>;
}

export const createTrancheStructureModel = ({
  domain,
  $userId,
  $clientId,
  $productDetails,
  $isGateOpen,
}: Params) => {
  const setEffectiveTime = createEvent<string | null>({ domain });
  const $effectiveTime = restore(setEffectiveTime, null);

  const setParentLoanProduct = createEvent<boolean>({ domain });
  const $isParentLoanProduct = restore(setParentLoanProduct, false);

  const setIsTranche = createEvent<boolean>({ domain });
  const $isTranche = restore(setIsTranche, false);

  const $isSimpleLoan = or($isTranche, not($isParentLoanProduct));

  const $productWithDetailsAndOperations =
    createStore<ProductWithDetailsAndOperations | null>(null, { domain });

  const getDetailsPlanOperationsForCreditStructureFx =
    attachDetailsPlanOperationsForCreditStructureFx({
      $userId,
      $clientId,
    });

  $productWithDetailsAndOperations.on(
    getDetailsPlanOperationsForCreditStructureFx.doneData,
    (_, payload) => payload,
  );

  const $trancheTabs = $productWithDetailsAndOperations.map(
    getMappedTrancheTabs,
  );

  const setActiveTrancheTabItemId = createEvent<string>({ domain });
  const $activeTrancheTabItemId = createStore<string>('', { domain })
    .on($trancheTabs, (_, payload) => payload[0]?.id ?? '')
    .on(setActiveTrancheTabItemId, (_, payload) => payload);

  sample({
    clock: [$isGateOpen, $productDetails],
    source: {
      productDetails: $productDetails,
      isGateOpen: $isGateOpen,
    },
    filter: ({ isGateOpen, productDetails }) =>
      isDefined(productDetails) && isGateOpen,
    fn: ({ productDetails }) => productDetails,
    target: getDetailsPlanOperationsForCreditStructureFx,
  });

  return {
    $effectiveTime,
    setEffectiveTime,
    $isParentLoanProduct,
    setParentLoanProduct,
    $isTranche,
    setIsTranche,
    $isSimpleLoan,
    $productWithDetailsAndOperations,
    getDetailsPlanOperationsForCreditStructureFx,
    $trancheTabs,
    $activeTrancheTabItemId,
    setActiveTrancheTabItemId,
  };
};


//

import type { Domain } from 'effector';
import { createDomain, createEvent, restore, sample } from 'effector';
import { createAction } from 'effector-action';
import { createForm } from 'effector-forms';
import { isEmpty } from 'lodash';
import { condition, or } from 'patronum';
import { modelFactory } from '@vtb-rtll-acrp/shared';

import { $clientId } from '~/entities/client';
import {
  $selectedRetailLoanProduct,
  $selectedRetailLoanProductId,
} from '~/entities/retail-loan-product';
import { $userId } from '~/entities/user';

import { Operation } from '~/features/operation';
import type { RetailLoanProductPaymentScheduleData } from '~/features/retail-loan-product';
import { RetailLoanProductPaymentSchedule } from '~/features/retail-loan-product';

import {
  attachFindAggregatePaymentScheduleInitialPlanFx,
  attachFindPaymentScheduleInitialPlanFx,
} from '../api';
import { operationFormFieldConfigs } from '../config';
import {
  getActiveTrancheData,
  getInterestRatesMappedData,
  getOperationFormMappedData,
  getPaymentScheduleMappedData,
} from '../lib';
import type { OperationFormFields } from '../types';

import { interestRatesModelFactory } from './interestRates';
import { createTranchesStateModel } from './tranchesState';
import { createTrancheStructureModel } from './trancheStructure';

export const retailLoanProductPaymentScheduleModelingPageModelFactory =
  modelFactory((parentDomain: Domain) => {
    const domain = createDomain(
      'RetailLoanProductPaymentScheduleModelingPage',
      { domain: parentDomain },
    );

    const operationModel = Operation.retailLoanProductFactory.createModel({
      domain,
      $userId,
      $clientId,
      $productId: $selectedRetailLoanProductId,
    });

    domain.onCreateStore((s) => s.reset(operationModel.Gate.close));

    const structureModel = createTrancheStructureModel({
      domain,
      $userId,
      $clientId,
      $productDetails: operationModel.lockingModel.$productDetails,
      $isGateOpen: operationModel.Gate.status,
    });

    const tranchesStateModel = createTranchesStateModel({
      domain,
      $activeTrancheTabItemId: structureModel.$activeTrancheTabItemId,
    });

    const setIgnoreForCalculation = createEvent<boolean>({ domain });
    const $ignoreForCalculation = restore(setIgnoreForCalculation, false);

    const setPaymentScheduleData =
      createEvent<RetailLoanProductPaymentScheduleData | null>({ domain });
    const $paymentScheduleData = restore(setPaymentScheduleData, null);

    const resetFormFields = createEvent<void>({ domain });

    const operationForm = createForm<OperationFormFields>({
      domain,
      fields: operationFormFieldConfigs({
        $effectiveTime: structureModel.$effectiveTime,
      }),
      validateOn: ['change', 'blur', 'submit'],
    });

    const interestRatesModel = interestRatesModelFactory.createModel({
      domain,
      $issueTime: operationForm.fields.issueTime.$value,
      $expirationTime: operationForm.fields.expirationTime.$value,
    });

    const $businessProduct = $selectedRetailLoanProduct.map(
      (product) => product?.businessProduct?.key ?? null,
    );

    const findPaymentScheduleInitialPlanFx =
      attachFindPaymentScheduleInitialPlanFx({
        $userId,
        $clientId,
        $isProductLocked: operationModel.lockingModel.$isLocked,
        $effectiveTime: structureModel.$effectiveTime,
        $businessProduct,
        $rateArrangement: interestRatesModel.$rateArrangement,
        $operationFormFieldsValues: operationForm.$values,
      });

    const findAggregatePaymentScheduleInitialPlanFx =
      attachFindAggregatePaymentScheduleInitialPlanFx({
        $userId,
        $clientId,
        $isProductLocked: operationModel.lockingModel.$isLocked,
        $effectiveTime: structureModel.$effectiveTime,
        $businessProduct,
        $rateArrangement: interestRatesModel.$rateArrangement,
        $operationFormFieldsValues: operationForm.$values,
      });

    const paymentScheduleModel =
      RetailLoanProductPaymentSchedule.factory.createModel({
        id: 'retail-loan-product:payment-schedule-modeling:payment-schedule',
        domain,
        $paymentScheduleData,
        hasUpdateControl: false,
      });

    operationModel.$isOperationPending.on(
      findPaymentScheduleInitialPlanFx.pending,
      (_, payload) => payload,
    );

    paymentScheduleModel.$isDataPending.on(
      or(
        findPaymentScheduleInitialPlanFx.pending,
        findAggregatePaymentScheduleInitialPlanFx.pending,
      ),
      (_, payload) => payload,
    );

    sample({
      clock: findPaymentScheduleInitialPlanFx.doneData,
      fn: getPaymentScheduleMappedData,
      target: setPaymentScheduleData,
    });

    sample({
      clock: $ignoreForCalculation,
      target: [interestRatesModel.tableModel.rowOperationsModel.$isAddControlDisabled],
    });

    // Синхронизация изменений формы, ставок и графика в кэш активного таба
    sample({
      clock: interestRatesModel.tableModel.$rows,
      target: tranchesStateModel.syncRatesTrigger,
    });

    sample({
      clock: operationForm.$values,
      target: tranchesStateModel.syncFormFieldsTrigger,
    });

    sample({
      clock: $ignoreForCalculation,
      target: tranchesStateModel.syncIgnoreForCalculationTrigger,
    });

    sample({
      clock: $paymentScheduleData,
      target: tranchesStateModel.syncPaymentScheduleTrigger,
    });

    // Инициализация данных при загрузке структуры или переключении таба
    createAction({
      clock: [
        structureModel.$productWithDetailsAndOperations,
        structureModel.$activeTrancheTabItemId,
      ],
      source: {
        activeTrancheTabItemId: structureModel.$activeTrancheTabItemId,
        productWithDetailsAndOperations:
          structureModel.$productWithDetailsAndOperations,
        ratesByTabId: tranchesStateModel.$ratesByTabId,
        formFieldsById: tranchesStateModel.$formFieldsById,
        ignoreForCalculationId: tranchesStateModel.$ignoreForCalculationId,
        paymentScheduleDataById: tranchesStateModel.$paymentScheduleDataById,
      },
      target: {
        setEffectiveTime: structureModel.setEffectiveTime,
        setParentLoanProduct: structureModel.setParentLoanProduct,
        setIsTranche: structureModel.setIsTranche,
        setIgnoreForCalculation,
        setPaymentScheduleData,
        setForm: operationForm.setForm,
        setTableRows: interestRatesModel.setTableRows,
      },
      fn: (
        {
          setEffectiveTime,
          setParentLoanProduct,
          setIsTranche,
          setForm,
          setTableRows,
          setIgnoreForCalculation,
          setPaymentScheduleData,
        },
        {
          activeTrancheTabItemId,
          productWithDetailsAndOperations,
          ratesByTabId,
          formFieldsById,
          ignoreForCalculationId,
          paymentScheduleDataById,
        },
      ) => {
        const activeTranche = getActiveTrancheData(
          productWithDetailsAndOperations,
          activeTrancheTabItemId,
        );

        if (!activeTranche) return;

        const {
          currentDetailsData,
          currentPlanOperations,
          baseProductInfo,
          isParentLoanProduct,
        } = activeTranche;

        setEffectiveTime(
          currentDetailsData.retailLoanProductInstance?.lifeSpan
            ?.effectiveTime ?? null,
        );
        setIsTranche(isParentLoanProduct && !baseProductInfo.isParent);
        setParentLoanProduct(isParentLoanProduct);

        // Задел под будущий агрегированный график: восстанавливаем график для любого таба
        const cachedSchedule =
          paymentScheduleDataById[activeTrancheTabItemId] ?? null;

        if (baseProductInfo.isParent) {
          if (cachedSchedule) {
            setPaymentScheduleData(cachedSchedule);
          }
          return;
        }

        const operationFormMappedData = getOperationFormMappedData(
          currentDetailsData,
          currentPlanOperations,
        );
        const interestRatesMappedData =
          getInterestRatesMappedData(currentDetailsData);

        setIgnoreForCalculation(
          Boolean(ignoreForCalculationId[activeTrancheTabItemId]),
        );
        setTableRows(
          ratesByTabId[activeTrancheTabItemId] ?? interestRatesMappedData,
        );

        const cachedFormFields = formFieldsById[activeTrancheTabItemId];
        setForm(
          !isEmpty(cachedFormFields)
            ? cachedFormFields
            : operationFormMappedData,
        );

        setPaymentScheduleData(cachedSchedule);
      },
    });

    // Сброс полей формы и ставок к исходным значениям активного транша
    createAction({
      clock: resetFormFields,
      source: {
        activeTrancheTabItemId: structureModel.$activeTrancheTabItemId,
        productWithDetailsAndOperations:
          structureModel.$productWithDetailsAndOperations,
      },
      target: {
        setIgnoreForCalculation,
        setForm: operationForm.setForm,
        setTableRows: interestRatesModel.setTableRows,
      },
      fn: (
        { setForm, setTableRows, setIgnoreForCalculation },
        { activeTrancheTabItemId, productWithDetailsAndOperations },
      ) => {
        const activeTranche = getActiveTrancheData(
          productWithDetailsAndOperations,
          activeTrancheTabItemId,
        );

        if (!activeTranche || activeTranche.baseProductInfo.isParent) return;

        const { currentDetailsData, currentPlanOperations } = activeTranche;

        const operationFormMappedData = getOperationFormMappedData(
          currentDetailsData,
          currentPlanOperations,
        );
        const interestRatesMappedData =
          getInterestRatesMappedData(currentDetailsData);

        setIgnoreForCalculation(false);
        setTableRows(interestRatesMappedData);

//

import type { Domain } from 'effector';
import { createDomain, createEvent, restore, sample } from 'effector';
import { createAction } from 'effector-action';
import { createForm } from 'effector-forms';
import { isEmpty } from 'lodash';
import { condition, or } from 'patronum';
import { modelFactory } from '@vtb-rtll-acrp/shared';

import { $clientId } from '~/entities/client';
import {
  $selectedRetailLoanProduct,
  $selectedRetailLoanProductId,
} from '~/entities/retail-loan-product';
import { $userId } from '~/entities/user';

import { Operation } from '~/features/operation';
import type { RetailLoanProductPaymentScheduleData } from '~/features/retail-loan-product';
import { RetailLoanProductPaymentSchedule } from '~/features/retail-loan-product';

import {
  attachFindAggregatePaymentScheduleInitialPlanFx,
  attachFindPaymentScheduleInitialPlanFx,
} from '../api';
import { operationFormFieldConfigs } from '../config';
import {
  getActiveTrancheData,
  getInterestRatesMappedData,
  getOperationFormMappedData,
  getPaymentScheduleMappedData,
} from '../lib';
import type { OperationFormFields } from '../types';

import { interestRatesModelFactory } from './interestRates';
import { createTranchesStateModel } from './tranchesState';
import { createTrancheStructureModel } from './trancheStructure';

export const retailLoanProductPaymentScheduleModelingPageModelFactory =
  modelFactory((parentDomain: Domain) => {
    const domain = createDomain(
      'RetailLoanProductPaymentScheduleModelingPage',
      { domain: parentDomain },
    );

    const operationModel = Operation.retailLoanProductFactory.createModel({
      domain,
      $userId,
      $clientId,
      $productId: $selectedRetailLoanProductId,
    });

    domain.onCreateStore((s) => s.reset(operationModel.Gate.close));

    const structureModel = createTrancheStructureModel({
      domain,
      $userId,
      $clientId,
      $productDetails: operationModel.lockingModel.$productDetails,
      $isGateOpen: operationModel.Gate.status,
    });

    const tranchesStateModel = createTranchesStateModel({
      domain,
      $activeTrancheTabItemId: structureModel.$activeTrancheTabItemId,
    });

    const setIgnoreForCalculation = createEvent<boolean>({ domain });
    const $ignoreForCalculation = restore(setIgnoreForCalculation, false);

    const setPaymentScheduleData =
      createEvent<RetailLoanProductPaymentScheduleData | null>({ domain });
    const $paymentScheduleData = restore(setPaymentScheduleData, null);

    const resetFormFields = createEvent<void>({ domain });

    const operationForm = createForm<OperationFormFields>({
      domain,
      fields: operationFormFieldConfigs({
        $effectiveTime: structureModel.$effectiveTime,
      }),
      validateOn: ['change', 'blur', 'submit'],
    });

    const interestRatesModel = interestRatesModelFactory.createModel({
      domain,
      $issueTime: operationForm.fields.issueTime.$value,
      $expirationTime: operationForm.fields.expirationTime.$value,
    });

    const $businessProduct = $selectedRetailLoanProduct.map(
      (product) => product?.businessProduct?.key ?? null,
    );

    const findPaymentScheduleInitialPlanFx =
      attachFindPaymentScheduleInitialPlanFx({
        $userId,
        $clientId,
        $isProductLocked: operationModel.lockingModel.$isLocked,
        $effectiveTime: structureModel.$effectiveTime,
        $businessProduct,
        $rateArrangement: interestRatesModel.$rateArrangement,
        $operationFormFieldsValues: operationForm.$values,
      });

    const findAggregatePaymentScheduleInitialPlanFx =
      attachFindAggregatePaymentScheduleInitialPlanFx({
        $userId,
        $clientId,
        $isProductLocked: operationModel.lockingModel.$isLocked,
        $effectiveTime: structureModel.$effectiveTime,
        $businessProduct,
        $rateArrangement: interestRatesModel.$rateArrangement,
        $operationFormFieldsValues: operationForm.$values,
      });

    const paymentScheduleModel =
      RetailLoanProductPaymentSchedule.factory.createModel({
        id: 'retail-loan-product:payment-schedule-modeling:payment-schedule',
        domain,
        $paymentScheduleData,
        hasUpdateControl: false,
      });

    operationModel.$isOperationPending.on(
      findPaymentScheduleInitialPlanFx.pending,
      (_, payload) => payload,
    );

    paymentScheduleModel.$isDataPending.on(
      or(
        findPaymentScheduleInitialPlanFx.pending,
        findAggregatePaymentScheduleInitialPlanFx.pending,
      ),
      (_, payload) => payload,
    );

    sample({
      clock: findPaymentScheduleInitialPlanFx.doneData,
      fn: getPaymentScheduleMappedData,
      target: setPaymentScheduleData,
    });

    sample({
      clock: $ignoreForCalculation,
      target: [
        interestRatesModel.tableModel.rowOperationsModel.$isAddControlDisabled,
      ],
    });

    sample({
      clock: interestRatesModel.tableModel.$rows,
      target: tranchesStateModel.syncRatesTrigger,
    });

    sample({
      clock: operationForm.$values,
      target: tranchesStateModel.syncFormFieldsTrigger,
    });

    sample({
      clock: $ignoreForCalculation,
      target: tranchesStateModel.syncIgnoreForCalculationTrigger,
    });

    sample({
      clock: $paymentScheduleData,
      target: tranchesStateModel.syncPaymentScheduleTrigger,
    });

    createAction({
      clock: [
        structureModel.$productWithDetailsAndOperations,
        structureModel.$activeTrancheTabItemId,
      ],
      source: {
        activeTrancheTabItemId: structureModel.$activeTrancheTabItemId,
        productWithDetailsAndOperations:
          structureModel.$productWithDetailsAndOperations,
        ratesByTabId: tranchesStateModel.$ratesByTabId,
        formFieldsById: tranchesStateModel.$formFieldsById,
        ignoreForCalculationId: tranchesStateModel.$ignoreForCalculationId,
        paymentScheduleDataById: tranchesStateModel.$paymentScheduleDataById,
      },
      target: {
        setEffectiveTime: structureModel.setEffectiveTime,
        setParentLoanProduct: structureModel.setParentLoanProduct,
        setIsTranche: structureModel.setIsTranche,
        setIgnoreForCalculation,
        setPaymentScheduleData,
        setForm: operationForm.setForm,
        setTableRows: interestRatesModel.setTableRows,
      },
      fn: (
        {
          setEffectiveTime,
          setParentLoanProduct,
          setIsTranche,
          setForm,
          setTableRows,
          setIgnoreForCalculation,
          setPaymentScheduleData,
        },
        {
          activeTrancheTabItemId,
          productWithDetailsAndOperations,
          ratesByTabId,
          formFieldsById,
          ignoreForCalculationId,
          paymentScheduleDataById,
        },
      ) => {
        const activeTranche = getActiveTrancheData(
          productWithDetailsAndOperations,
          activeTrancheTabItemId,
        );

        if (!activeTranche) return;

        const {
          currentDetailsData,
          currentPlanOperations,
          baseProductInfo,
          isParentLoanProduct,
        } = activeTranche;

        setEffectiveTime(
          currentDetailsData.retailLoanProductInstance?.lifeSpan
            ?.effectiveTime ?? null,
        );
        setIsTranche(isParentLoanProduct && !baseProductInfo.isParent);
        setParentLoanProduct(isParentLoanProduct);

        const cachedSchedule =
          paymentScheduleDataById[activeTrancheTabItemId] ?? null;

        if (baseProductInfo.isParent) {
          if (cachedSchedule) {
            setPaymentScheduleData(cachedSchedule);
          }
          return;
        }

        const operationFormMappedData = getOperationFormMappedData(
          currentDetailsData,
          currentPlanOperations,
        );
        const interestRatesMappedData =
          getInterestRatesMappedData(currentDetailsData);

        setIgnoreForCalculation(
          Boolean(ignoreForCalculationId[activeTrancheTabItemId]),
        );
        setTableRows(
          ratesByTabId[activeTrancheTabItemId] ?? interestRatesMappedData,
        );

        const cachedFormFields = formFieldsById[activeTrancheTabItemId];
        setForm(
          !isEmpty(cachedFormFields)
            ? cachedFormFields
            : operationFormMappedData,
        );

        setPaymentScheduleData(cachedSchedule);
      },
    });

    createAction({
      clock: resetFormFields,
      source: {
        activeTrancheTabItemId: structureModel.$activeTrancheTabItemId,
        productWithDetailsAndOperations:
          structureModel.$productWithDetailsAndOperations,
      },
      target: {
        setIgnoreForCalculation,
        setForm: operationForm.setForm,
        setTableRows: interestRatesModel.setTableRows,
      },
      fn: (
        { setForm, setTableRows, setIgnoreForCalculation },
        { activeTrancheTabItemId, productWithDetailsAndOperations },
      ) => {
        const activeTranche = getActiveTrancheData(
          productWithDetailsAndOperations,
          activeTrancheTabItemId,
        );

        if (!activeTranche || activeTranche.baseProductInfo.isParent) return;

        const { currentDetailsData, currentPlanOperations } = activeTranche;

        const operationFormMappedData = getOperationFormMappedData(
          currentDetailsData,
          currentPlanOperations,
        );
        const interestRatesMappedData =
          getInterestRatesMappedData(currentDetailsData);

        setIgnoreForCalculation(false);
        setTableRows(interestRatesMappedData);
        setForm(operationFormMappedData);
      },
    });

    sample({
      clock: operationModel.execute,
      target: operationForm.submit,
    });

    sample({
      clock: operationForm.formValidated,
      target: condition({
        if: $isSimpleLoan,
        then: findPaymentScheduleInitialPlanFx,

else: findAggregatePaymentScheduleInitialPlanFx,
}),
});
return {
$trancheTabs: structureModel.$trancheTabs,
$activeTrancheTabItemId: structureModel.$activeTrancheTabItemId,
setActiveTrancheTabItemId: structureModel.setActiveTrancheTabItemId,
operationModel,
operationForm,
interestRatesModel,
paymentScheduleModel,
$isParentLoanProduct: structureModel.$isParentLoanProduct,
$isTranche: structureModel.$isTranche,
$isSimpleLoan: structureModel.$isSimpleLoan,
setIgnoreForCalculation,
$ignoreForCalculation,
resetFormFields,
};
});

//

import type { Domain, EventCallable, Store } from 'effector';
import { createEvent, restore, sample } from 'effector';

interface Params<T> {
  domain: Domain;
  clock: EventCallable<T>;
  $activeTrancheTabItemId: Store<string>;
  filter?: (value: T) => boolean;
}

export const createTabRecordSync = <T>({
  domain,
  clock,
  $activeTrancheTabItemId,
  filter,
}: Params<T>) => {
  const setRecord = createEvent<Record<string, T>>({ domain });
  const $record = restore(setRecord, {});

  sample({
    clock,
    source: {
      record: $record,
      activeTabId: $activeTrancheTabItemId,
    },
    filter: ({ activeTabId }, value) =>
      Boolean(activeTabId) && (filter ? filter(value) : true),
    fn: ({ record, activeTabId }, value) => ({
      ...record,
      [activeTabId]: value,
    }),
    target: setRecord,
  });

  return $record;
};

