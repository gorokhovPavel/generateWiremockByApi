import { attach, type Store } from 'effector';
import { ensureDefined } from '@vtb-rtll-acrp/shared';
import type { DetailDataResponse, NewPlanOperationDataResponse } from '~/shared/api/types';

import {
  attachGetRetailLoanProductDetailsFx,
  attachGetRetailLoanProductPlanOperationsFx,
  type BaseAccountProductInfo,
  isParentLoanProduct,
} from '~/entities/retail-loan-product';

import type { ProductWithDetailsAndOperations } from '../types';

type AttachParams = {
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
};

type ProductDetailsAndOperationsItem = {
  details: DetailDataResponse;
  planOperations: NewPlanOperationDataResponse;
};

const buildBaseProductInfoList = (
  productDetails: DetailDataResponse,
  isParent: boolean,
): BaseAccountProductInfo[] => {
  const parentInfo: BaseAccountProductInfo = {
    id: ensureDefined(productDetails.retailLoanProductInstance?.id),
    isParent,
  };

  if (!isParent) {
    return [parentInfo];
  }

  const tranchesInfo: BaseAccountProductInfo[] = (
    productDetails.retailLoanProductInstance?.tranches ?? []
  ).map((tranche) => ({
    id: ensureDefined(tranche.id),
    isParent: false,
  }));

  return [parentInfo, ...tranchesInfo];
};

export const attachDetailsPlanOperationsForCreditStructureFx = ({
  $userId,
  $clientId,
}: AttachParams) => {
  const getDetailsFx = attachGetRetailLoanProductDetailsFx({ $userId, $clientId });
  const getPlanOperationsFx = attachGetRetailLoanProductPlanOperationsFx({ $userId, $clientId });

  const fetchSingleProductData = async (
    productId: string,
  ): Promise<ProductDetailsAndOperationsItem> => {
    const [details, planOperations] = await Promise.all([
      getDetailsFx(productId).catch(() => ({} as DetailDataResponse)),
      getPlanOperationsFx(productId).catch(() => ({} as NewPlanOperationDataResponse)),
    ]);

    return { details, planOperations };
  };

  return attach({
    effect: async (productDetails: DetailDataResponse): Promise<ProductWithDetailsAndOperations> => {
      const parentProductId = ensureDefined(productDetails.retailLoanProductInstance?.id);
      const isParent = isParentLoanProduct(productDetails);
      const baseProductInfoList = buildBaseProductInfoList(productDetails, isParent);

      const parentPlanOperations = await getPlanOperationsFx(parentProductId).catch(
        () => ({} as NewPlanOperationDataResponse),
      );

      if (!isParent) {
        return {
          isParentLoanProduct: false,
          baseProductInfoList,
          detailsData: [productDetails],
          planOperationsData: [parentPlanOperations],
        };
      }

      const trancheIds = baseProductInfoList.slice(1).map((item) => item.id);
      const tranchesResults = await Promise.all(trancheIds.map(fetchSingleProductData));

      return {
        isParentLoanProduct: true,
        baseProductInfoList,
        detailsData: [productDetails, ...tranchesResults.map((item) => item.details)],
        planOperationsData: [
          parentPlanOperations,
          ...tranchesResults.map((item) => item.planOperations),
        ],
      };
    },
  });
};
