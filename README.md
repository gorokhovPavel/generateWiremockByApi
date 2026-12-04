import type { DetailDataResponse, NewPlanOperationDataResponse } from '~/shared/api/types';

import type { BaseAccountProductInfo } from '~/entities/retail-loan-product';

export type OperationFormFields = {
  issueTime: string;
  type: string;
  amountValue: string;
  currency: string;
  expirationTime: string;
  firstPayDate: string;
  accrualDay: string;
  accrualDateShift: string;
  dayPay: string;
  repaymentType: string;
  repaymentPeriodicity: string;
  repaymentDateShift: string;
  countPeriodDelay: string;
};

export type InterestRateFormFields = {
  startDate: string;
  interestRate: string;
};

export type InterestRatesTableRow = {
  id: string;
  startDate: string | undefined;
  interestRate: string | undefined;
};

export enum InterestRateFormDrawerModeType {
  ADD = 'add',
  EDIT = 'edit',
}

export type ProductWithDetailsAndOperations = {
  isParentLoanProduct: boolean;
  baseProductInfoList: BaseAccountProductInfo[];
  detailsData: DetailDataResponse[];
  planOperationsData: NewPlanOperationDataResponse[];
};

export type TrancheTabItem = {
  id: string;
  content: string;
};

export type ActiveTrancheData = {
  currentDetailsData: DetailDataResponse;
  currentPlanOperations: NewPlanOperationDataResponse;
  baseProductInfo: BaseAccountProductInfo;
  isParentLoanProduct: boolean;
};

//

import { assertDefined, Currency, ShortDateUtils } from '@vtb-rtll-acrp/shared';
import type { DetailDataResponse, NewPlanOperationDataResponse } from '~/shared/api/types';

import { getPlanConditionArrangement } from '~/entities/retail-loan-product';

import type { OperationFormFields } from '../types';

export const DEFAULT_OPERATION_FORM_FIELDS: OperationFormFields = {
  issueTime: '',
  type: '',
  amountValue: '0',
  currency: Currency.RUB,
  expirationTime: '',
  firstPayDate: '',
  accrualDay: '1',
  accrualDateShift: '',
  dayPay: '1',
  repaymentType: '',
  repaymentPeriodicity: '',
  repaymentDateShift: '',
  countPeriodDelay: '0',
};

export const getOperationFormMappedData = (
  productDetails: DetailDataResponse | null,
  planOperations: NewPlanOperationDataResponse | null,
): OperationFormFields => {
  const product = productDetails?.retailLoanProductInstance;
  const planOperationsInfo = getPlanConditionArrangement(
    planOperations?.retailLoanProductInstancePlanConditionArrangement,
  );

  if (!product || !planOperationsInfo) {
    return { ...DEFAULT_OPERATION_FORM_FIELDS };
  }

  assertDefined(product, 'product');
  assertDefined(planOperationsInfo, 'planOperationsInfo');

  const issueTime = product.issueTime ?? '';
  const expirationTime = product.lifeSpan?.expirationTime ?? '';

  return {
    ...DEFAULT_OPERATION_FORM_FIELDS,
    issueTime: issueTime ? ShortDateUtils.format(new Date(issueTime)) : '',
    type: product.typeCode ?? '',
    amountValue: String(product.amount?.value ?? 0),
    expirationTime: expirationTime ? ShortDateUtils.format(new Date(expirationTime)) : '',
    accrualDay: String(planOperationsInfo.dayEndCalc),
    accrualDateShift: planOperationsInfo.shiftDayEndCalc ?? '',
    dayPay: String(planOperationsInfo.dayPay),
    repaymentType: planOperationsInfo.typeCalcSum ?? '',
    repaymentPeriodicity: planOperationsInfo.typeCalcDate ?? '',
    repaymentDateShift: planOperationsInfo.shiftDayPay ?? '',
    countPeriodDelay: String(planOperationsInfo.countPeriodDelay),
  };
};

//

