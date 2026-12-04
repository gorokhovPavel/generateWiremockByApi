import { isDefined, ShortDateUtils } from '@vtb-rtll-acrp/shared';

import type {
  DetailDataResponse,
  NewPlanOperationDataResponse,
} from '~/shared/api/types';

import { DEFAULT_OPERATION_FORM_FIELDS } from '../constants';
import type { OperationFormFields } from '../types';

import { getPlanConditionArrangement } from './getPlanConditionArrangement';

const formatApiDate = (date?: string): string =>
  date ? ShortDateUtils.format(new Date(date)) : '';

export const getOperationFormMappedData = (
  productDetails: DetailDataResponse | null,
  planOperations: NewPlanOperationDataResponse | null,
): OperationFormFields => {
  const product = productDetails?.retailLoanProductInstance;

  if (!product) {
    return { ...DEFAULT_OPERATION_FORM_FIELDS };
  }

  const productFields: Partial<OperationFormFields> = {
    issueTime: formatApiDate(product.issueTime),
    expirationTime: formatApiDate(product.lifeSpan?.expirationTime),
    ...(product.typeCode && { type: product.typeCode }),
    ...(isDefined(product.amount?.value) && {
      amountValue: String(product.amount.value),
    }),
  };

  const planInfo = getPlanConditionArrangement(
    planOperations?.retailLoanProductInstancePlanConditionArrangement,
  );

  if (!planInfo) {
    return {
      ...DEFAULT_OPERATION_FORM_FIELDS,
      ...productFields,
    };
  }

  return {
    ...DEFAULT_OPERATION_FORM_FIELDS,
    ...productFields,
    accrualDay: String(planInfo.dayEndCalc),
    accrualDateShift: planInfo.shiftDayEndCalc ?? '',
    dayPay: String(planInfo.dayPay),
    repaymentType: planInfo.typeCalcSum ?? '',
    repaymentPeriodicity: planInfo.typeCalcDate ?? '',
    repaymentDateShift: planInfo.shiftDayPay ?? '',
    countPeriodDelay: String(planInfo.countPeriodDelay),
  };
};
 
