import type { Effect, Store } from 'effector';
import { createEffect, createStore } from 'effector';
import { assertDefined, ensureDefined } from '@vtb-rtll-acrp/shared';
import type { DetailDataResponse, NewPlanOperationDataResponse } from '~/shared/api/types';

import type { BaseAccountProductInfo } from '~/entities/retail-loan-product';
import {
  attachGetPlanOperationsFx,
  attachGetRetailLoanProductDetailsFx,
  getProductTrancheRelationship,
  RetailLoanProductRelatedProductType,
} from '~/entities/retail-loan-product';

import type { ProductWithDetailsAndOperations } from '../types';

interface Params {
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
}

const extractTranchesBaseInfo = (
  productDetails: DetailDataResponse,
  parentProductId: string,
): BaseAccountProductInfo[] => {
  const relatedProducts = productDetails.retailLoanProductInstance?.relatedProducts ?? [];

  return relatedProducts
    .filter(
      (item) =>
        item.type === RetailLoanProductRelatedProductType.TRANCHE &&
        item.productInstance?.id !== parentProductId,
    )
    .map((tranche) => ({
      id: ensureDefined(tranche.productInstance?.id),
      system: tranche.productInstance?.system ?? null,
      isParent: false,
    }));
};

export const attachDetailsPlanOperationsForCreditStructureFx = ({
  $userId,
  $clientId,
}: Params): Effect<DetailDataResponse | null, ProductWithDetailsAndOperations> => {
  return createEffect(async (productDetails: DetailDataResponse | null) => {
    assertDefined(productDetails, 'productDetails');

    const productId = ensureDefined(productDetails.lockInfo?.productInstanceId);

    const getRetailLoanProductDetailsFx = (id: string | null) =>
      attachGetRetailLoanProductDetailsFx({
        $userId,
        $clientId,
        $productId: createStore(id),
      });

    const getPlanOperationsFx = (id: string | null) =>
      attachGetPlanOperationsFx({
        $userId,
        $clientId,
        $productId: createStore(id),
      });

    const { isParentLoanProduct, parentProductId } = getProductTrancheRelationship({
      productId,
      productDetails,
    });

    const relatedProducts = productDetails.retailLoanProductInstance?.relatedProducts ?? [];
    const parentProduct = relatedProducts.find(
      (item) => item.type === RetailLoanProductRelatedProductType.PARENT,
    );

    const rootProductBaseInfo: BaseAccountProductInfo = {
      id: productId,
      isParent: isParentLoanProduct,
      system: parentProduct?.productInstance?.system ?? null,
    };

    if (!isParentLoanProduct) {
      const parentPlanOperations = await getPlanOperationsFx(productId)();

      return {
        isParentLoanProduct,
        baseProductInfoList: [rootProductBaseInfo],
        planOperationsData: [parentPlanOperations],
        detailsData: [productDetails],
      };
    }

    const tranchesBaseProductInfoList = extractTranchesBaseInfo(
      productDetails,
      ensureDefined(parentProductId),
    );

    const tranchesResults = await Promise.all(
      tranchesBaseProductInfoList.map(async ({ id }) => {
        const [details, planOperations] = await Promise.all([
          getRetailLoanProductDetailsFx(id)().catch(() => ({} as DetailDataResponse)),
          getPlanOperationsFx(id)().catch(() => ({} as NewPlanOperationDataResponse)),
        ]);

        return { details, planOperations };
      }),
    );

    return {
      isParentLoanProduct,
      baseProductInfoList: [...tranchesBaseProductInfoList, rootProductBaseInfo],
      planOperationsData: [
        ...tranchesResults.map((item) => item.planOperations),
      ],
      detailsData: [
        ...tranchesResults.map((item) => item.details),
        productDetails,
      ],
    };
  });
};
