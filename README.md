import { isEmpty } from 'lodash';
import {
  getDateApiString,
  getDateTimeApiString,
  parseFormattedNumber,
} from '@vtb-rtll-acrp/shared';

import type { InitialPlanOperationClientCalculateUiRequest } from '~/shared/api/types';

import type {
  InterestRatesTableRow,
  OperationFormFields,
  ProductWithDetailsAndOperations,
} from '../types';

import { getInterestRatesMappedData } from './getInterestRatesMappedData';
import { getOperationFormMappedData } from './getOperationFormMappedData';
import { mapRowsToRateArrangement } from './mapRowsToRateArrangement';

type AggregateRequestData = NonNullable<
  InitialPlanOperationClientCalculateUiRequest['data']
>;

type TrancheItemDto = NonNullable<
  AggregateRequestData['retailLoanProductInstanceListNotCreated']
>[number];

type PlanConditionArrangementDto = NonNullable<
  NonNullable<
    TrancheItemDto['retailLoanProductInstance']
  >['arrangements']
>['retailLoanProductInstancePlanConditionArrangement'][number];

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

  const retailLoanProductInstanceListNotCreated =
    baseProductInfoList.reduce<TrancheItemDto[]>((acc, baseInfo, index) => {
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
            currency: formFields.currency as NonNullable<
              TrancheItemDto['retailLoanProductInstance']
            >['amount']['currency'],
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
                shiftDayEndCalc:
                  formFields.accrualDateShift as PlanConditionArrangementDto['shiftDayEndCalc'],
                shiftDayPay:
                  formFields.repaymentDateShift as PlanConditionArrangementDto['shiftDayPay'],
                typeCalcDate:
                  formFields.repaymentPeriodicity as PlanConditionArrangementDto['typeCalcDate'],
                typeCalcSum:
                  formFields.repaymentType as PlanConditionArrangementDto['typeCalcSum'],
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
        type: formFields.type as TrancheItemDto['type'],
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
