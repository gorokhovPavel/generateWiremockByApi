import { ensureDefined } from '@vtb-rtll-acrp/shared';

import type { ProductWithDetailsAndOperations, TrancheTabItem } from '../types';

const AGGREGATED_SCHEDULE_SUFFIX = ' (Агрегированный график)';
const UNKNOWN_PRODUCT_LABEL = 'Неизвестный продукт';

export const getMappedTrancheTabs = (
  data: ProductWithDetailsAndOperations | null,
): TrancheTabItem[] => {
  const detailsData = data?.detailsData ?? [];
  const baseProductInfoList = data?.baseProductInfoList ?? [];

  const sortedDetailsData = [...detailsData].sort((a, b) => {
    const aIsParent = baseProductInfoList[detailsData.indexOf(a)]?.isParent;
    const bIsParent = baseProductInfoList[detailsData.indexOf(b)]?.isParent;

    if (!aIsParent && !bIsParent) {
      const aTime = a.retailLoanProductInstance?.issueTime || '';
      const bTime = b.retailLoanProductInstance?.issueTime || '';

      return aTime.localeCompare(bTime);
    }

    if (aIsParent) return 1;
    if (bIsParent) return -1;

    return 0;
  });

  return sortedDetailsData.map((item) => {
    const baseInfo = baseProductInfoList[sortedDetailsData.indexOf(item)];
    const isParent = Boolean(baseInfo?.isParent);
    const suffix = isParent ? AGGREGATED_SCHEDULE_SUFFIX : '';
    const productNumber = item.retailLoanProductInstance?.number ?? baseInfo?.id ?? UNKNOWN_PRODUCT_LABEL;

    return {
      id: ensureDefined(baseInfo?.id),
      content: `${productNumber}${suffix}`,
    };
  });
};

//

import type { ActiveTrancheData, ProductWithDetailsAndOperations } from '../types';

export const getActiveTrancheData = (
  productWithDetailsAndOperations: ProductWithDetailsAndOperations | null,
  activeTrancheTabItemId: string,
): ActiveTrancheData | null => {
  if (!productWithDetailsAndOperations || !activeTrancheTabItemId) {
    return null;
  }

  const { baseProductInfoList, detailsData, planOperationsData, isParentLoanProduct } =
    productWithDetailsAndOperations;

  const currentTrancheIndex = baseProductInfoList.findIndex(
    (item) => item.id === activeTrancheTabItemId,
  );

  if (currentTrancheIndex === -1) {
    return null;
  }

  return {
    currentDetailsData: detailsData[currentTrancheIndex],
    currentPlanOperations: planOperationsData[currentTrancheIndex],
    baseProductInfo: baseProductInfoList[currentTrancheIndex],
    isParentLoanProduct,
  };
};

//

export { getActiveTrancheData } from './getActiveTrancheData';
export { getInterestRatesMappedData } from './getInterestRatesMappedData';
export { getMappedTrancheTabs } from './getMappedTrancheTabs';
export { DEFAULT_OPERATION_FORM_FIELDS, getOperationFormMappedData } from './getOperationFormMappedData';
export { getPaymentScheduleMappedData } from './getPaymentScheduleMappedData';


//

