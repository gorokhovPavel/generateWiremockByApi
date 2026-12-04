import { isEmpty } from 'lodash';
import {
  getDateApiString,
  getDateTimeApiString,
  parseFormattedNumber,
} from '@vtb-rtll-acrp/shared';

import type {
  API2201Api1InitialPlanOperationClientCalculateRequest,
  RetailLoanProductInstanceDtoTypeEnum,
} from '~/shared/api/types';

import type {
  InterestRatesTableRow,
  OperationFormFields,
  ProductWithDetailsAndOperations,
} from '../types';

import { getInterestRatesMappedData } from './getInterestRatesMappedData';
import { getOperationFormMappedData } from './getOperationFormMappedData';
import { mapRowsToRateArrangement } from './mapRowsToRateArrangement';

type AggregateRequestData =
  API2201Api1InitialPlanOperationClientCalculateRequest['ruVtbRetailLoanDtoRequestPaymentSheduleInitialplanoperationClientPaymentScheduleInitialPlanOperationClientCalculateUiRequest']['data'];

interface Params {
  clientId: string;
  defaultBusinessProduct: string | null;
  defaultEffectiveTime: string | null;
  productWithDetailsAndOperations: ProductWithDetailsAndOperations | null;
  formFieldsById: Record<string, OperationFormFields>;
  ratesByTabId: Record<string, InterestRatesTableRow[]>;
  ignoreForCalculationId: Record<string, boolean>;
}

export const getAggregatePaymentScheduleRequestData = ({
  clientId,
  defaultBusinessProduct,
  defaultEffectiveTime,
  productWithDetailsAndOperations,
  formFieldsById,
  ratesByTabId,
  ignoreForCalculationId,
}: Params): AggregateRequestData | null => {
  const baseProductInfoList =
    productWithDetailsAndOperations?.baseProductInfoList ?? [];
  const detailsData = productWithDetailsAndOperations?.detailsData ?? [];
  const planOperationsData =
    productWithDetailsAndOperations?.planOperationsData ?? [];

  const parentIndex = baseProductInfoList.findIndex((item) => item.isParent);
  const parentDetails =
    parentIndex !== -1 ? detailsData[parentIndex] : undefined;

  const lineEffectiveTime =
    parentDetails?.retailLoanProductInstance?.lifeSpan?.effectiveTime ??
    defaultEffectiveTime ??
    '';

  const retailLoanProductInstanceListNotCreated = baseProductInfoList.reduce<
    NonNullable<AggregateRequestData['retailLoanProductInstanceListNotCreated']>
  >((acc, baseInfo, index) => {
    if (baseInfo.isParent || ignoreForCalculationId[baseInfo.id]) {
      return acc;
    }

    const detail = detailsData[index];
    const planOperations = planOperationsData[index];

    if (!detail) {
      return acc;
    }

    const cachedFormFields = formFieldsById[baseInfo.id];
    const formFields = !isEmpty(cachedFormFields)
      ? cachedFormFields
      : getOperationFormMappedData(detail, planOperations);

    const rateRows =
      ratesByTabId[baseInfo.id] ?? getInterestRatesMappedData(detail);

    const trancheBusinessProduct =
      detail.retailLoanProductInstance?.businessProduct?.key ??
      defaultBusinessProduct ??
      '';

    const trancheEffectiveTime =
      detail.retailLoanProductInstance?.lifeSpan?.effectiveTime ??
      lineEffectiveTime;

    acc.push({
      retailLoanProductInstance: {
        amount: {
          currency: formFields.currency,
          value: parseFormattedNumber(formFields.amountValue),
        },
        arrangements: {
          retailLoanProductInstancePlanConditionArrangement: [
            {
              countPeriodDelay: Number(formFields.countPeriodDelay),
              dayEndCalc: Number(formFields.accrualDay),
              dayPay: Number(formFields.dayPay),
              firstPayDate: formFields.firstPayDate
                ? getDateApiString(formFields.firstPayDate)
                : undefined,
              shiftDayEndCalc: formFields.accrualDateShift,
              shiftDayPay: formFields.repaymentDateShift,
              typeCalcDate: formFields.repaymentPeriodicity,
              typeCalcSum: formFields.repaymentType,
            },
          ],
          retailLoanProductInstanceRateArrangement:
            mapRowsToRateArrangement(rateRows),
        },
      },
      businessProduct: trancheBusinessProduct,
      issueTime: getDateTimeApiString(formFields.issueTime),
      lifeSpan: {
        effectiveTime: trancheEffectiveTime,
        expirationTime: getDateTimeApiString(formFields.expirationTime),
      },
      participants: {
        party: {
          id: clientId,
        },
      },
      type: formFields.type as RetailLoanProductInstanceDtoTypeEnum,
    });

    return acc;
  }, []);

  if (!retailLoanProductInstanceListNotCreated.length) {
    return null;
  }

  return {
    retailLoanLineInstance: {
      lifeSpan: {
        effectiveTime: lineEffectiveTime,
      },
    },
    retailLoanProductInstanceListNotCreated,
  };
};

//

import type { Effect, Store } from 'effector';
import { attach } from 'effector';
import { assertDefined, ensureDefined } from '@vtb-rtll-acrp/shared';

import { RetailLoanProductApi } from '~/shared/api/bindings';
import type {
  API2201Api1InitialPlanOperationClientCalculateRequest,
  NewPlanOperationClientCalculateUiResponse,
} from '~/shared/api/types';

import { getAggregatePaymentScheduleRequestData } from '../lib';
import type {
  InterestRatesTableRow,
  OperationFormFields,
  ProductWithDetailsAndOperations,
} from '../types';

interface Params {
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
  $isProductLocked: Store<boolean | null>;
  $businessProduct: Store<string | null>;
  $effectiveTime: Store<string | null>;
  $productWithDetailsAndOperations: Store<ProductWithDetailsAndOperations | null>;
  $formFieldsById: Store<Record<string, OperationFormFields>>;
  $ratesByTabId: Store<Record<string, InterestRatesTableRow[]>>;
  $ignoreForCalculationId: Store<Record<string, boolean>>;
}

export const attachFindAggregatePaymentScheduleInitialPlanFx = ({
  $userId,
  $clientId,
  $businessProduct,
  $effectiveTime,
  $productWithDetailsAndOperations,
  $formFieldsById,
  $ratesByTabId,
  $ignoreForCalculationId,
}: Params): Effect<unknown, NewPlanOperationClientCalculateUiResponse, Error> =>
  attach({
    source: {
      userId: $userId,
      clientId: $clientId,
      businessProduct: $businessProduct,
      effectiveTime: $effectiveTime,
      productWithDetailsAndOperations: $productWithDetailsAndOperations,
      formFieldsById: $formFieldsById,
      ratesByTabId: $ratesByTabId,
      ignoreForCalculationId: $ignoreForCalculationId,
    },
    effect: RetailLoanProductApi.initialPlanOperationClientCalculateFx,
    mapParams: (
      _: unknown,
      {
        userId,
        clientId,
        businessProduct,
        effectiveTime,
        productWithDetailsAndOperations,
        formFieldsById,
        ratesByTabId,
        ignoreForCalculationId,
      },
    ): API2201Api1InitialPlanOperationClientCalculateRequest => {
      assertDefined(userId, 'userId');
      assertDefined(clientId, 'clientId');

      const requestData = getAggregatePaymentScheduleRequestData({
        clientId,
        defaultBusinessProduct: businessProduct,
        defaultEffectiveTime: effectiveTime,
        productWithDetailsAndOperations,
        formFieldsById,
        ratesByTabId,
        ignoreForCalculationId,
      });

      assertDefined(requestData, 'requestData');

      return {
        ruVtbRetailLoanDtoRequestPaymentSheduleInitialplanoperationClientPaymentScheduleInitialPlanOperationClientCalculateUiRequest:
          {
            data: requestData,
          },
        xEpaSub: ensureDefined(userId),
      };
    },
  });

//

const findAggregatePaymentScheduleInitialPlanFx =
  attachFindAggregatePaymentScheduleInitialPlanFx({
    $userId,
    $clientId,
    $isProductLocked: operationModel.lockingModel.$isLocked,
    $effectiveTime: trancheStructureModel.$effectiveTime,
    $businessProduct,
    $productWithDetailsAndOperations:
      trancheStructureModel.$productWithDetailsAndOperations,
    $formFieldsById: tranchesStateModel.$formFieldsById,
    $ratesByTabId: tranchesStateModel.$ratesByTabId,
    $ignoreForCalculationId: tranchesStateModel.$ignoreForCalculationId,
  });

//

// На табе транша — валидируем форму; на табе агрегированного графика — проверяем, что есть хотя бы 1 активный транш
sample({
  clock: operationModel.execute,
  source: {
    isSimpleLoan: trancheStructureModel.$isSimpleLoan,
    productWithDetailsAndOperations:
      trancheStructureModel.$productWithDetailsAndOperations,
    ignoreForCalculationId: tranchesStateModel.$ignoreForCalculationId,
  },
  filter: ({
    isSimpleLoan,
    productWithDetailsAndOperations,
    ignoreForCalculationId,
  }) => {
    if (isSimpleLoan) return true;

    const tranches =
      productWithDetailsAndOperations?.baseProductInfoList.filter(
        (item) => !item.isParent,
      ) ?? [];

    return tranches.some((tranche) => !ignoreForCalculationId[tranche.id]);
  },
  target: condition({
    if: trancheStructureModel.$isSimpleLoan,
    then: operationForm.submit,
    else: findAggregatePaymentScheduleInitialPlanFx,
  }),
});

sample({
  clock: operationForm.formValidated,
  target: findPaymentScheduleInitialPlanFx,
});
