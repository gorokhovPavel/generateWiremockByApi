// ../lib/tranchesHelpers.ts (или добавить в существующий файл в ../lib)
import type { SelectFieldOption } from '@vtb-rt11-acrp/shared';
import {
  assertDefined,
  getNormalizedDateFromShortDateFormat,
} from '@vtb-rt11-acrp/shared';
import type {
  DetailDataResponse,
  ProdProfileLoanDetailsResponse,
} from '~/shared/api/types';
import {
  getTrancheNumberWithSubsidySuffix,
  isSubsidizedProduct,
  RetailLoanProductFundingSourceType,
  RetailLoanProductRelatedProductType,
} from '~/entities/retail-loan-product';
import type { SubsidizedTrancheCode } from '~/entities/retail-loan-product';
import {
  fundingSourceTypeOptions,
  PRODUCT_CODE_MORTGAGE,
} from '../constants';
import { getTrancheLoanDetailsMinMaxDates } from './getTrancheLoanDetailsMinMaxDates'; // ваш существующий импорт из ../lib
import type {
  EarlyRepaymentMinMaxDates,
  TrancheDetailsReturnType,
} from '../types';

export interface TrancheBaseProductItem {
  id: string;
  number: string;
}

export const extractTrancheIdsFromProductDetails = (
  productDetails: DetailDataResponse | null,
): string[] => {
  assertDefined(
    productDetails?.retailLoanProductInstance?.relatedProducts,
    'relatedProducts',
  );

  return productDetails.retailLoanProductInstance.relatedProducts
    .filter(
      (item) =>
        item.type === RetailLoanProductRelatedProductType.TRANCHE,
    )
    .map((item) => {
      assertDefined(item.productInstance?.id, 'productId');

      return item.productInstance.id;
    });
};

export const mapTranchesBaseProductData = (
  tranches: TrancheDetailsReturnType[] | null,
): TrancheBaseProductItem[] => {
  if (!tranches) {
    return [];
  }

  return tranches.map((item) => ({
    id: item.id,
    number: getTrancheNumberWithSubsidySuffix(item.data),
  }));
};

export const buildTrancheSelectOptions = (
  tranches: TrancheDetailsReturnType[] | null,
  onlySubsidized = false,
): SelectFieldOption[] => {
  const products = tranches ?? [];
  const filteredProducts = onlySubsidized
    ? products.filter((item) =>
        isSubsidizedProduct(
          (item.data.retailLoanProductInstance?.productCode ??
            null) as SubsidizedTrancheCode,
        ),
      )
    : products;

  return filteredProducts.map((tranche) => ({
    label: getTrancheNumberWithSubsidySuffix(tranche.data),
    value: tranche.id,
  }));
};

export const buildLoanDetailsCheckResult = ({
  isParentLoanProduct,
  isGrantParentLoanProduct,
  loanDetails,
  trancheProductsDetails,
  productDetails,
}: {
  isParentLoanProduct: boolean;
  isGrantParentLoanProduct: boolean;
  loanDetails: ProdProfileLoanDetailsResponse | null;
  trancheProductsDetails: TrancheDetailsReturnType[] | null;
  productDetails: DetailDataResponse | null;
}): {
  earlyRepaymentMinMaxDates: EarlyRepaymentMinMaxDates;
  grantTrancheFieldOptions: SelectFieldOption[] | null;
  fundingSourceTypeFieldOptions: SelectFieldOption[] | null;
} => {
  let earlyRepaymentMinMaxDates: EarlyRepaymentMinMaxDates = {};
  let grantTrancheFieldOptions: SelectFieldOption[] | null = null;
  let fundingSourceTypeFieldOptions: SelectFieldOption[] | null = null;

  if (isGrantParentLoanProduct) {
    grantTrancheFieldOptions = buildTrancheSelectOptions(
      trancheProductsDetails,
      false,
    );

    const hasSubsidizedGrantTranches =
      trancheProductsDetails?.some((item) =>
        isSubsidizedProduct(
          (item.data.retailLoanProductInstance?.productCode ??
            null) as SubsidizedTrancheCode,
        ),
      ) ?? false;

    if (!hasSubsidizedGrantTranches) {
      fundingSourceTypeFieldOptions = fundingSourceTypeOptions.filter(
        (item) =>
          item.value !== RetailLoanProductFundingSourceType.STATE_SUBSID,
      );
    }
  }

  if (isParentLoanProduct) {
    earlyRepaymentMinMaxDates =
      getTrancheLoanDetailsMinMaxDates(loanDetails);

    if (
      productDetails?.retailLoanProductInstance?.productCode ===
      PRODUCT_CODE_MORTGAGE
    ) {
      fundingSourceTypeFieldOptions = fundingSourceTypeOptions.filter(
        (item) =>
          item.value !== RetailLoanProductFundingSourceType.STATE_SUBSID,
      );
    }
  } else {
    const rawMinDateValue =
      loanDetails?.data?.loanDetail?.openDate ?? null;
    const minDate = rawMinDateValue
      ? new Date(rawMinDateValue)
      : undefined;

    const rawMaxDateValue =
      loanDetails?.data?.loanDetail?.expireDate ?? null;
    const maxDate = rawMaxDateValue
      ? new Date(rawMaxDateValue)
      : undefined;

    earlyRepaymentMinMaxDates = {
      minDate,
      maxDate,
    };
  }

  return {
    earlyRepaymentMinMaxDates,
    grantTrancheFieldOptions,
    fundingSourceTypeFieldOptions,
  };
};

export const parseShortDateToDate = (rawDateString: string): Date =>
  new Date(getNormalizedDateFromShortDateFormat(rawDateString.trim()));

//

// ../lib/orderValidationHelpers.ts
import type {
  AccountOperationListResponse,
  NewRequirementsListResponse,
  ProdProfileLoanDetailsResponse,
  RepaymentRequirementsLineResponseDto,
} from '~/shared/api/types';
import {
  hasAccountOperationsOnEarlyRepaymentDate,
  validateAccountOperations,
  validateProductDates,
  validateRepaymentRequirements,
} from './index'; // ваши существующие хелперы из ../lib
import type { ValidationResult } from '../types';
import type { TrancheBaseProductItem } from './tranchesHelpers';

export const validateAllRepaymentRequirements = ({
  isParentLoanProduct,
  requirements,
  requirementsLine,
  selectedRegisterType,
  isNeedOpenAccount47423,
}: {
  isParentLoanProduct: boolean;
  requirements: NewRequirementsListResponse | null;
  requirementsLine: RepaymentRequirementsLineResponseDto | null;
  selectedRegisterType: string;
  isNeedOpenAccount47423: boolean;
}): ValidationResult => {
  let result: ValidationResult = { valid: true, error: '' };

  if (isParentLoanProduct) {
    const involvements =
      requirementsLine?.data?.retailLoanProductInstance?.involvement ?? [];

    for (const involvement of involvements) {
      result = validateRepaymentRequirements({
        requirements: involvement,
        selectedRegisterType,
        isNeedOpenAccount47423,
      });

      if (!result.valid) {
        break;
      }
    }
  } else {
    result = validateRepaymentRequirements({
      requirements,
      selectedRegisterType,
      isNeedOpenAccount47423,
    });
  }

  return result;
};

export const validateAllProductDates = ({
  isGrantParentLoanProduct,
  isParentLoanProduct,
  grantTrancheId,
  tranchesBaseProductData,
  loanDetails,
  earlyRepaymentDate,
}: {
  isGrantParentLoanProduct: boolean;
  isParentLoanProduct: boolean;
  grantTrancheId: string | null;
  tranchesBaseProductData: TrancheBaseProductItem[];
  loanDetails: ProdProfileLoanDetailsResponse | null;
  earlyRepaymentDate: Date;
}): ValidationResult => {
  let result: ValidationResult = { valid: true, error: '' };

  if (isGrantParentLoanProduct) {
    const grantTrancheNumber =
      tranchesBaseProductData.find((item) => item.id === grantTrancheId)
        ?.number ?? '';

    const grantTrancheLoanDetails =
      loanDetails?.data?.loanDetail?.trancheList?.find(
        (item) => item.number === grantTrancheNumber,
      ) ?? null;

    const grantTrancheLoanDetail = loanDetails?.data?.loanDetail;

    const grantTrancheOpenDate =
      grantTrancheLoanDetails?.openDate ??
      grantTrancheLoanDetail?.openDate;
    const grantTrancheExpireDate =
      grantTrancheLoanDetails?.expireDate ??
      grantTrancheLoanDetail?.expireDate;
    const grantTranchePlanningPaymentDate =
      grantTrancheLoanDetails?.planningPaymentDate ??
      grantTrancheLoanDetail?.planningPaymentDate;

    return validateProductDates({
      earlyRepaymentDate,
      productDates: {
        openDate: grantTrancheOpenDate ?? null,
        expireDate: grantTrancheExpireDate ?? null,
        planningPaymentDate: grantTranchePlanningPaymentDate ?? null,
      },
    });
  }

  if (isParentLoanProduct) {
    const tranches = loanDetails?.data?.loanDetail?.trancheList ?? [];

    if (tranches.length > 0) {
      for (const tranche of tranches) {
        const trancheLoanDetails =
          loanDetails?.data?.loanDetail?.trancheList?.find(
            (item) => item.number === tranche.number,
          ) ?? null;

        result = validateProductDates({
          earlyRepaymentDate,
          productDates: {
            // eslint-disable-next-line @typescript-eslint/no-explicit-any, @typescript-eslint/no-unsafe-member-access
            openDate: (trancheLoanDetails as unknown as any)?.openDate ?? null, // TODO: временная заглушка
            // eslint-disable-next-line @typescript-eslint/no-explicit-any, @typescript-eslint/no-unsafe-member-access
            expireDate: (trancheLoanDetails as unknown as any)?.expireDate ?? null, // TODO: временная заглушка
            planningPaymentDate:
              trancheLoanDetails?.planningPaymentDate ?? null,
          },
        });

        if (!result.valid) {
          break;
        }
      }
    }

    return result;
  }

  const loanDetailsData = loanDetails?.data?.loanDetail;

  return validateProductDates({
    earlyRepaymentDate,
    productDates: {
      openDate: loanDetailsData?.openDate ?? null,
      expireDate: loanDetailsData?.expireDate ?? null,
      planningPaymentDate: loanDetailsData?.planningPaymentDate ?? null,
    },
  });
};

export const validateAllAccountOperations = async ({
  productId,
  trancheIds,
  grantTrancheId,
  isGrantParentLoanProduct,
  isParentLoanProduct,
  earlyRepaymentDate,
  getAccountOperations,
}: {
  productId: string | null;
  trancheIds: string[];
  grantTrancheId: string | null;
  isGrantParentLoanProduct: boolean;
  isParentLoanProduct: boolean;
  earlyRepaymentDate: Date;
  getAccountOperations: (
    id: string | null,
  ) => Promise<AccountOperationListResponse>;
}): Promise<{
  validationResult: ValidationResult;
  foundAccountOperationOnEarlyRepaymentDate: boolean;
}> => {
  let validationResult: ValidationResult = { valid: true, error: '' };
  let foundAccountOperationOnEarlyRepaymentDate = false;

  if (isGrantParentLoanProduct) {
    const accountOperations = await getAccountOperations(grantTrancheId);

    validationResult = validateAccountOperations({
      earlyRepaymentDate,
      accountOperations,
    });

    foundAccountOperationOnEarlyRepaymentDate =
      hasAccountOperationsOnEarlyRepaymentDate({
        earlyRepaymentDate,
        accountOperations,
      });
  } else if (isParentLoanProduct) {
    const tranchesAccountOperations: AccountOperationListResponse[] = [];

    for (const trancheId of trancheIds) {
      const accountOperations = await getAccountOperations(trancheId);

      validationResult = validateAccountOperations({
        earlyRepaymentDate,
        accountOperations,
      });

      if (!validationResult.valid) {
        break;
      }

      tranchesAccountOperations.push(accountOperations);
    }

    foundAccountOperationOnEarlyRepaymentDate =
      tranchesAccountOperations.findIndex((accountOperations) =>
        hasAccountOperationsOnEarlyRepaymentDate({
          earlyRepaymentDate,
          accountOperations,
        }),
      ) !== -1;
  } else {
    const accountOperations = await getAccountOperations(productId);

    validationResult = validateAccountOperations({
      earlyRepaymentDate,
      accountOperations,
    });

    foundAccountOperationOnEarlyRepaymentDate =
      hasAccountOperationsOnEarlyRepaymentDate({
        earlyRepaymentDate,
        accountOperations,
      });
  }

  return {
    validationResult,
    foundAccountOperationOnEarlyRepaymentDate,
  };
};

//

// ./productDetails/index.ts (или ./productDetailsModel.ts)

//


import type { Domain, EventCallable, Store } from 'effector';
import { createEvent, createStore, restore, sample } from 'effector';
import { createAction } from 'effector-action';
import type { Form } from 'effector-forms';
import { not } from 'patronum';
import type { SelectFieldOption } from '@vtb-rt11-acrp/shared';
import { modelFactory } from '@vtb-rt11-acrp/shared';
import type {
  DetailDataResponse,
  NewArrangementDetailResponseDto,
  ProdProfileLoanDetailsResponse,
} from '~/shared/api/types';
import {
  getProductTrancheRelationship,
  RetailLoanProductFundingSourceType,
  validateRetailLoanProductStatusOnActive,
} from '~/entities/retail-loan-product';
import {
  attachGetFullArrangementDetailFx,
  attachGetLoanDetailsFx,
  attachGetRetailLoanProductDetailsFx,
  attachGetTrancheProductsDetailsFx,
} from '../../api';
import {
  earlyRepaymentOrderTypeOptions,
  earlyRepaymentOrderTypeOptionsBasic,
  fundingSourceTypeOptions,
} from '../../constants';
import {
  buildLoanDetailsCheckResult,
  buildTrancheSelectOptions,
  extractTrancheIdsFromProductDetails,
  isMilitaryMortgage,
  isPlanConditionTypeIndividual,
  mapTranchesBaseProductData,
  validateOnEmptyProductTranches,
  validateProductTranches,
} from '../../lib';
import type {
  EarlyRepaymentMinMaxDates,
  OperationFormFields,
  TrancheDetailsReturnType,
} from '../../types';

interface Params {
  domain: Domain;
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
  $clientFullname: Store<string>;
  $productId: Store<string | null>;
  $productNumber: Store<string | null>;
  $selectedRetailLoanProductId: Store<string | null>;
  $selectedRetailLoanProductSystem: Store<string | null>;
  operationForm: Form<OperationFormFields>;
  startAvailabilityChecksAfterLock: EventCallable<void>;
  availabilityChecksDone: EventCallable<void>;
  availabilityChecksFail: EventCallable<string>;
  setPaymentScheduleHasDefaultTypeSwitcher: EventCallable<boolean>;
  onLoanDetailsLoaded: EventCallable<void>;
}

export const productDetailsModelFactory = modelFactory(
  ({
    domain,
    $userId,
    $clientId,
    $clientFullname,
    $productId,
    $productNumber,
    $selectedRetailLoanProductId,
    $selectedRetailLoanProductSystem,
    operationForm,
    startAvailabilityChecksAfterLock,
    availabilityChecksDone,
    availabilityChecksFail,
    setPaymentScheduleHasDefaultTypeSwitcher,
    onLoanDetailsLoaded,
  }: Params) => {
    const setIsParentLoanProduct = createEvent<boolean>({ domain });
    const $isParentLoanProduct = restore(setIsParentLoanProduct, false);

    const setIsGrantParentLoanProduct = createEvent<boolean>({ domain });
    const $isGrantParentLoanProduct = restore(
      setIsGrantParentLoanProduct,
      false,
    );

    const setEarlyRepaymentMinMaxDates =
      createEvent<EarlyRepaymentMinMaxDates>({ domain });
    const $earlyRepaymentMinMaxDates = restore(
      setEarlyRepaymentMinMaxDates,
      {},
    );

    const setOrderTypeFieldOptions = createEvent<SelectFieldOption[]>({
      domain,
    });
    const $orderTypeFieldOptions = restore(
      setOrderTypeFieldOptions,
      earlyRepaymentOrderTypeOptions,
    );

    const setGrantTrancheFieldOptions = createEvent<SelectFieldOption[]>({
      domain,
    });
    const $grantTrancheFieldOptions = createStore<SelectFieldOption[]>(
      [],
      { domain },
    ).on(setGrantTrancheFieldOptions, (_, payload) => payload);

    const setFundingSourceTypeFieldOptions = createEvent<SelectFieldOption[]>({
      domain,
    });
    const $fundingSourceTypeFieldOptions = createStore<SelectFieldOption[]>(
      fundingSourceTypeOptions,
      { domain },
    ).on(setFundingSourceTypeFieldOptions, (_, payload) => payload);

    const getProductDetailsFx = attachGetRetailLoanProductDetailsFx({
      $userId,
      $clientId,
      $productId,
    });

    const getArrangementDetailFx = attachGetFullArrangementDetailFx({
      $userId,
      $clientId,
      $clientFullname,
      $productId: $selectedRetailLoanProductId,
      $productSystem: $selectedRetailLoanProductSystem,
    });

    const $productDetails = createStore<DetailDataResponse | null>(null, {
      domain,
    }).on(getProductDetailsFx.doneData, (_, payload) => payload ?? []);

    const $arrangementDetails =
      createStore<NewArrangementDetailResponseDto | null>(null, {
        domain,
      }).on(getArrangementDetailFx.doneData, (_, payload) => payload ?? null);

    const $isStateSubsidSourceType =
      operationForm.fields.fundingSourceType.$value.map(
        (data) =>
          data === (RetailLoanProductFundingSourceType.STATE_SUBSID as string),
      );

    const $isNotIndividualType = not(
      $arrangementDetails.map(isPlanConditionTypeIndividual),
    );

    const getTrancheProductsDetailsFx = attachGetTrancheProductsDetailsFx({
      $userId,
      $clientId,
    });

    const $trancheProductsDetails = createStore<
      TrancheDetailsReturnType[] | null
    >(null, { domain }).on(
      getTrancheProductsDetailsFx.doneData,
      (_, payload) => payload ?? [],
    );

    const $trancheIds = $trancheProductsDetails.map(
      (tranches) => tranches?.map((tranche) => tranche.id) ?? [],
    );

    const getLoanDetailsFx = attachGetLoanDetailsFx({
      $userId,
      $clientId,
      $productNumber,
    });

    const $loanDetails = createStore<ProdProfileLoanDetailsResponse | null>(
      null,
      { domain },
    ).on(getLoanDetailsFx.doneData, (_, payload) => payload ?? null);

    const $tranchesBaseProductData = $trancheProductsDetails.map(
      mapTranchesBaseProductData,
    );

    sample({
      clock: startAvailabilityChecksAfterLock,
      target: [getProductDetailsFx, getArrangementDetailFx],
    });

    sample({
      clock: getProductDetailsFx.fail,
      target: availabilityChecksFail.prepend(
        () => 'Не удалось получить информацию о ЭКП',
      ),
    });

    createAction({
      clock: getProductDetailsFx.doneData,
      source: $productId,
      target: {
        availabilityChecksFail,
        getLoanDetailsFx,
        getTrancheProductsDetailsFx,
        setIsParentLoanProduct,
        setIsGrantParentLoanProduct,
        setPaymentScheduleHasDefaultTypeSwitcher,
        setOrderTypeFieldOptions,
      },
      fn: (
        {
          availabilityChecksFail,
          getLoanDetailsFx,
          getTrancheProductsDetailsFx,
          setIsParentLoanProduct,
          setIsGrantParentLoanProduct,
          setPaymentScheduleHasDefaultTypeSwitcher,
          setOrderTypeFieldOptions,
        },
        productId,
        productDetails,
      ) => {
        const activeStatusError =
          validateRetailLoanProductStatusOnActive(productDetails);
        const productTrancheRelationship = getProductTrancheRelationship({
          productId,
          productDetails,
        });

        let error: string | undefined;

        if (productTrancheRelationship.isTranche) {
          error =
            'Выполнение операции невозможно. Экземпляр кредитного продукта не должен быть траншем.';
        } else if (productTrancheRelationship.isParentLoanProduct) {
          setIsParentLoanProduct(true);
          setPaymentScheduleHasDefaultTypeSwitcher(false);

          if (productTrancheRelationship.isGrantParentLoanProduct) {
            setIsGrantParentLoanProduct(true);
          }

          const emptyProductTranchesError =
            validateOnEmptyProductTranches(productDetails);

          error = activeStatusError || emptyProductTranchesError;
        } else {
          error = activeStatusError;
        }

        if (error) {
          availabilityChecksFail(error);
        } else if (productTrancheRelationship.isParentLoanProduct) {
          const trancheIds =
            extractTrancheIdsFromProductDetails(productDetails);
          getTrancheProductsDetailsFx(trancheIds);
        } else {
          getLoanDetailsFx();
        }

        if (isMilitaryMortgage(productDetails)) {
          setOrderTypeFieldOptions(earlyRepaymentOrderTypeOptionsBasic);
        }
      },
    });

    sample({
      clock: getTrancheProductsDetailsFx.fail,
      target: availabilityChecksFail.prepend(
        () => 'Не удалось получить детальную информацию о траншах кредитного договора',
      ),
    });

    createAction({
      clock: getTrancheProductsDetailsFx.doneData,
      target: {
        availabilityChecksFail,
        getLoanDetailsFx,
      },
      fn: ({ availabilityChecksFail, getLoanDetailsFx }, trancheProductsDetails) => {
        const error = validateProductTranches(trancheProductsDetails);

        if (error) {
          availabilityChecksFail(error);
        } else {
          getLoanDetailsFx();
        }
      },
    });

    sample({
      clock: getLoanDetailsFx.fail,
      target: availabilityChecksFail.prepend(
        () => 'Не удалось получить информацию о кредитном договоре',
      ),
    });

    sample({
      clock: getLoanDetailsFx.done,
      target: onLoanDetailsLoaded,
    });

    sample({
      clock: $isStateSubsidSourceType,
      source: {
        trancheProductsDetails: $trancheProductsDetails,
        isGrantParentLoanProduct: $isGrantParentLoanProduct,
      },
      filter: ({ isGrantParentLoanProduct }) => isGrantParentLoanProduct,
      fn: ({ trancheProductsDetails }, isStateSubsidSourceType) =>
        buildTrancheSelectOptions(
          trancheProductsDetails,
          isStateSubsidSourceType,
        ),
      target: setGrantTrancheFieldOptions,
    });

    createAction({
      clock: getLoanDetailsFx.done,
      source: {
        isParentLoanProduct: $isParentLoanProduct,
        isGrantParentLoanProduct: $isGrantParentLoanProduct,
        loanDetails: $loanDetails,
        trancheProductsDetails: $trancheProductsDetails,
        productDetails: $productDetails,
      },
      target: {
        setEarlyRepaymentMinMaxDates,


},
) => {
const result = buildLoanDetailsCheckResult({
isParentLoanProduct,
isGrantParentLoanProduct,
loanDetails,
trancheProductsDetails,
productDetails,
});
if (result.grantTrancheFieldOptions) {
setGrantTrancheFieldOptions(result.grantTrancheFieldOptions);
}
if (result.fundingSourceTypeFieldOptions) {
setFundingSourceTypeFieldOptions(
result.fundingSourceTypeFieldOptions,
);
}
setEarlyRepaymentMinMaxDates(result.earlyRepaymentMinMaxDates);
availabilityChecksDone();
},
});
return {
$isParentLoanProduct,
$isGrantParentLoanProduct,
$earlyRepaymentMinMaxDates,
$orderTypeFieldOptions,
$grantTrancheFieldOptions,
$fundingSourceTypeFieldOptions,
$productDetails,
$arrangementDetails,
$trancheProductsDetails,
$trancheIds,
$loanDetails,
$tranchesBaseProductData,
$isStateSubsidSourceType,
$isNotIndividualType,
getProductDetailsFx,
getLoanDetailsFx,
};
},
);

//

// ./orderValidation/index.ts
import type { Domain, EventCallable, Store } from 'effector';
import {
  combine,
  createEffect,
  createEvent,
  createStore,
  sample,
} from 'effector';
import { createAction } from 'effector-action';
import type { Form } from 'effector-forms';
import { and, or } from 'patronum';
import { createVisibilityToggle, modelFactory } from '@vtb-rt11-acrp/shared';
import type {
  DetailDataResponse,
  NewRequirementsListResponse,
  ProdProfileLoanDetailsResponse,
  RepaymentRequirementsLineResponseDto,
} from '~/shared/api/types';
import {
  attachGetAccountOperationsFx,
  attachGetRepaymentRequirementsFx,
  attachGetRepaymentRequirementsLineFx,
} from '../../api';
import {
  parseShortDateToDate,
  validateAllAccountOperations,
  validateAllProductDates,
  validateAllRepaymentRequirements,
} from '../../lib';
import type { TrancheBaseProductItem } from '../../lib';
import type {
  OperationFormFields,
  ValidateOrderParamsFxParams,
} from '../../types';

interface Params {
  domain: Domain;
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
  $productId: Store<string | null>;
  $productDetails: Store<DetailDataResponse | null>;
  $loanDetails: Store<ProdProfileLoanDetailsResponse | null>;
  $trancheIds: Store<string[]>;
  $tranchesBaseProductData: Store<TrancheBaseProductItem[]>;
  $isParentLoanProduct: Store<boolean>;
  $isGrantParentLoanProduct: Store<boolean>;
  $isNotIndividualType: Store<boolean>;
  $selectedRegisterAccountType: Store<string>;
  $isNeedOpenAccount47423: Store<boolean>;
  setIsNeedOpenAccount47423Value: EventCallable<boolean>;
  registerCellSelected: EventCallable<unknown>;
  operationForm: Form<OperationFormFields>;
  debouncedEarlyRepaymentDateChanged: EventCallable<unknown>;
  resetAfterEarlyRepaymentDateChange: EventCallable<void>;
  getOrdersFx: () => Promise<unknown>;
}

export const orderValidationModelFactory = modelFactory(
  ({
    domain,
    $userId,
    $clientId,
    $productId,
    $productDetails,
    $loanDetails,
    $trancheIds,
    $tranchesBaseProductData,
    $isParentLoanProduct,
    $isGrantParentLoanProduct,
    $isNotIndividualType,
    $selectedRegisterAccountType,
    $isNeedOpenAccount47423,
    setIsNeedOpenAccount47423Value,
    registerCellSelected,
    operationForm,
    debouncedEarlyRepaymentDateChanged,
    resetAfterEarlyRepaymentDateChange,
    getOrdersFx,
  }: Params) => {
    const hasAccountOperationsOnEarlyRepaymentDateWarningVisibility =
      createVisibilityToggle({
        domain,
        initial: false,
      });

    const getRepaymentRequirementsFx = attachGetRepaymentRequirementsFx({
      $clientId,
      $productId,
      $earlyRepaymentDate: operationForm.fields.earlyRepaymentDate.$value,
    });

    const $requirements =
      createStore<NewRequirementsListResponse | null>(null, { domain }).on(
        getRepaymentRequirementsFx.doneData,
        (_, payload) => payload ?? null,
      );

    const getRepaymentRequirementsLineFx =
      attachGetRepaymentRequirementsLineFx({
        $userId,
        $clientId,
        $productId,
        $operationDate: operationForm.fields.earlyRepaymentDate.$value,
        $productDetails,
      });

    const $requirementsLine =
      createStore<RepaymentRequirementsLineResponseDto | null>(null, {
        domain,
      }).on(
        getRepaymentRequirementsLineFx.doneData,
        (_, payload) => payload ?? null,
      );

    const getAccountOperationsFx = attachGetAccountOperationsFx({
      $clientId,
      $earlyRepaymentDate: operationForm.fields.earlyRepaymentDate.$value,
    });

    const validateOrderParams = createEvent<void>({ domain });

    const validateOrderParamsFx = createEffect(
      async ({
        productId,
        trancheIds,
        grantTrancheId,
        tranchesBaseProductData,
        isParentLoanProduct,
        isGrantParentLoanProduct,
        earlyRepaymentDate,
        loanDetails,
        selectedRegisterType,
        isNeedOpenAccount47423,
      }: ValidateOrderParamsFxParams) => {
        const productsDatesValidationResult = validateAllProductDates({
          isGrantParentLoanProduct,
          isParentLoanProduct,
          grantTrancheId,
          tranchesBaseProductData,
          loanDetails,
          earlyRepaymentDate,
        });

        if (!productsDatesValidationResult.valid) {
          throw new Error(productsDatesValidationResult.error);
        }

        // Проверяем наличие заявок на ЧДП/ПДП в процессе
        const orders = await getOrdersFx().then(
          (res: any) =>
            res?.data?.orders?.filter(
              (order: { status: string }) =>
                order.status === 'CREATED' ||
                order.status === 'PROCESSING',
            ) ?? [],
        );

        if (orders.length > 0) {
          throw new Error(
            'По договору есть неотмененные заявки позднее текущей даты. Для отмены заявки на исполнении поле "Основание операции" является обязательным для заполнения.',
          );
        }

        // Проверяем наличие требований
        const requirements = isParentLoanProduct
          ? null
          : await getRepaymentRequirementsFx();
        const requirementsLine = isParentLoanProduct
          ? await getRepaymentRequirementsLineFx()
          : null;

        const requirementsValidationResult = validateAllRepaymentRequirements({
          isParentLoanProduct,
          requirements,
          requirementsLine,
          selectedRegisterType,
          isNeedOpenAccount47423,
        });

        if (!requirementsValidationResult.valid) {
          throw new Error(requirementsValidationResult.error);
        }

        // Проверяем продуктовые операции
        const {
          validationResult: accountOperationsValidationResult,
          foundAccountOperationOnEarlyRepaymentDate,
        } = await validateAllAccountOperations({
          productId,
          trancheIds,
          grantTrancheId,
          isGrantParentLoanProduct,
          isParentLoanProduct,
          earlyRepaymentDate,
          getAccountOperations: (id) => getAccountOperationsFx(id),
        });

        if (!accountOperationsValidationResult.valid) {
          throw new Error(accountOperationsValidationResult.error);
        }

        return {
          foundAccountOperationOnEarlyRepaymentDate,
        };
      },
    );

    const $isOrderParamsValidationInProgress = validateOrderParamsFx.pending;

    const $isEarlyRepaymentDateDisabled = or(
      $isOrderParamsValidationInProgress,
      and($isGrantParentLoanProduct, not(operationForm.fields.grantTranche.$value)),
    );

    const setValidationError = createEvent<string>({ domain });
    const $validationError = createStore<string>('', { domain })
      .on(validateOrderParamsFx.failData, (_, payload) => payload.message)
      .on(setValidationError, (_, payload) => payload);

    const $hasValidationError = $validationError.map(Boolean);

    const setIsOrderParamsValidated = createEvent<boolean>({ domain });
    const $isOrderParamsValidated = createStore<boolean>(false, { domain })
      .on(validateOrderParamsFx, () => false)
      .on(validateOrderParamsFx.done, () => true)
      .on(setIsOrderParamsValidated, (_, payload) => payload);

    const $fundingSourceTypeValid = combine(
      {
        isLegalEntity: $isNotIndividualType,
        hasValue: operationForm.fields.fundingSourceType.$value.map(Boolean),
      },
      ({ isLegalEntity, hasValue }) => !isLegalEntity || hasValue,
    );

    const setEarlyRepaymentDateLastValue = createEvent<Date | null>({
      domain,
    });
    const $earlyRepaymentDateLastValue = createStore<Date | null>(null, {
      domain,
    }).on(setEarlyRepaymentDateLastValue, (_, payload) => payload);

    createAction({
      clock: debouncedEarlyRepaymentDateChanged,
      source: {
        isValid: operationForm.fields.earlyRepaymentDate.$isValid,
        currentEarlyRepaymentDate:
          operationForm.fields.earlyRepaymentDate.$value.map(
            parseShortDateToDate,
          ),
        previousEarlyRepaymentDate: $earlyRepaymentDateLastValue,
        productId: $productId,
        trancheIds: $trancheIds,
        grantTrancheId: operationForm.fields.grantTranche.$value,
        tranchesBaseProductData: $tranchesBaseProductData,
        isParentLoanProduct: $isParentLoanProduct,
        isGrantParentLoanProduct: $isGrantParentLoanProduct,
        loanDetails: $loanDetails,
        selectedRegisterType: $selectedRegisterAccountType,
        isNeedOpenAccount47423: $isNeedOpenAccount47423,
      },
      target: {
        validateOrderParamsFx,
        resetAfterEarlyRepaymentDateChange,
        setEarlyRepaymentDateLastValue,
      },
      fn: (
        {
          validateOrderParamsFx,
          resetAfterEarlyRepaymentDateChange,
          setEarlyRepaymentDateLastValue,
        },
        {
          isValid,
          currentEarlyRepaymentDate,
          previousEarlyRepaymentDate,
          productId,
          trancheIds,
          grantTrancheId,
          tranchesBaseProductData,
          isParentLoanProduct,
          isGrantParentLoanProduct,
          loanDetails,
          selectedRegisterType,
          isNeedOpenAccount47423,
        },
      ) => {
        const isEarlyRepaymentDateChanged =
          isValid &&
          currentEarlyRepaymentDate.getTime() !==
            previousEarlyRepaymentDate?.getTime();

        if (isEarlyRepaymentDateChanged) {
          resetAfterEarlyRepaymentDateChange();
          setEarlyRepaymentDateLastValue(currentEarlyRepaymentDate);

          validateOrderParamsFx({
            productId,
            trancheIds,
            grantTrancheId,
            tranchesBaseProductData,
            isParentLoanProduct,
            isGrantParentLoanProduct,
            earlyRepaymentDate: currentEarlyRepaymentDate,
            loanDetails,
            selectedRegisterType,
            isNeedOpenAccount47423,
if (!requirementsValidationResult.valid) {
setValidationError(requirementsValidationResult.error);
}
},
});
return {
hasAccountOperationsOnEarlyRepaymentDateWarningVisibility,
$isOrderParamsValidationInProgress,
$isEarlyRepaymentDateDisabled,
$validationError,
$hasValidationError,
$isOrderParamsValidated,
$fundingSourceTypeValid,
};
},
);

//

// ./orderRegistration/index.ts
import type { Domain, EventCallable, Store } from 'effector';
import { createEvent, createStore, sample, split } from 'effector';
import { createAction } from 'effector-action';
import type { Form } from 'effector-forms';
import { and, not } from 'patronum';
import {
  formatNumberFromFormValue,
  modelFactory,
} from '@vtb-rt11-acrp/shared';
import type {
  AccountOpenRetailLoanProductInstanceAccountDto,
  NewEarlyRepaymentGetOrderUiResponse,
} from '~/shared/api/types';
import {
  isDateBeforeOrEqualToday,
  isDateBeforeToday,
} from '~/shared/lib/data';
import {
  attachGetOrderEarlyRepaymentFx,
  attachRegisterEarlyRepaymentOrderFx,
} from '../../api';
import type { OperationFormFields } from '../../types';

interface Params {
  domain: Domain;
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
  $productId: Store<string | null>;
  $productNumber: Store<string | null>;
  $isGrantParentLoanProduct: Store<boolean>;
  $order: Store<NewEarlyRepaymentGetOrderUiResponse | null>;
  $selectedClientAccount: Store<unknown>;
  $selectedRegisterAccount: Store<unknown>;
  $openedAccount47423: Store<AccountOpenRetailLoanProductInstanceAccountDto | null>;
  $thirdPartyClientId: Store<string | null>;
  $isNeedOpenAccount47423: Store<boolean>;
  accountOpenFx: EventCallable<void> & { done: EventCallable<unknown> };
  accountOpeningSkipped: EventCallable<void>;
  $isLocked: Store<boolean>;
  $unlockRetailLoanProductFxPending: Store<boolean>;
  $isUnlockAndExecutePending: Store<boolean>;
  unlockProduct: EventCallable<void>;
  unlockRetailLoanProductFxDone: EventCallable<unknown>;
  unlockRetailLoanProductFxFail: EventCallable<unknown>;
  startLockingChecks: EventCallable<void>;
  operationExecute: EventCallable<void>;
  operationGateOpen: EventCallable<unknown>;
  operationGateClose: EventCallable<unknown>;
  operationFinished: EventCallable<string | null>;
  checkOnPollingNecessityWithDelay: EventCallable<string>;
  $isOperationPending: Store<boolean>;
  operationForm: Form<OperationFormFields>;
  $fundingSourceTypeValid: Store<boolean>;
  $isOrderParamsValidationInProgress: Store<boolean>;
  $isGetOrderPending: Store<boolean>;
  $hasValidationError: Store<boolean>;
  $isOrderParamsValidated: Store<boolean>;
  resetOperationData: EventCallable<void>;
}

export const orderRegistrationModelFactory = modelFactory(
  ({
    domain,
    $userId,
    $clientId,
    $productId,
    $productNumber,
    $isGrantParentLoanProduct,
    $order,
    $selectedClientAccount,
    $selectedRegisterAccount,
    $openedAccount47423,
    $thirdPartyClientId,
    $isNeedOpenAccount47423,
    accountOpenFx,
    accountOpeningSkipped,
    $isLocked,
    $unlockRetailLoanProductFxPending,
    $isUnlockAndExecutePending,
    unlockProduct,
    unlockRetailLoanProductFxDone,
    unlockRetailLoanProductFxFail,
    startLockingChecks,
    operationExecute,
    operationGateOpen,
    operationGateClose,
    operationFinished,
    checkOnPollingNecessityWithDelay,
    $isOperationPending,
    operationForm,
    $fundingSourceTypeValid,
    $isOrderParamsValidationInProgress,
    $isGetOrderPending,
    $hasValidationError,
    $isOrderParamsValidated,
    resetOperationData,
  }: Params) => {
    const $canGetOrder = and(
      operationForm.fields.earlyRepaymentDate.$isValid,
      operationForm.fields.earlyRepaymentDate.$value.map(Boolean),
      operationForm.fields.orderType.$value.map(Boolean),
      $fundingSourceTypeValid,
      operationForm.fields.earlyRepaymentTotalAmount.$isValid,
      operationForm.fields.earlyRepaymentTotalAmount.$value.map(
        (value) => formatNumberFromFormValue(value) > 0,
      ),
      not($isOrderParamsValidationInProgress),
      not($isGetOrderPending),
      not($hasValidationError),
      $isOrderParamsValidated,
    );

    const getOrder = createEvent<void>({ domain });

    const registerEarlyRepaymentOrderFx =
      attachRegisterEarlyRepaymentOrderFx({
        $userId,
        $clientId,
        $productId,
        $productNumber,
        $grantTrancheId: operationForm.fields.grantTranche.$value,
        $operationBasis: operationForm.fields.operationBasis.$value,
        $earlyRepaymentDate: operationForm.fields.earlyRepaymentDate.$value,
        $applicationType: operationForm.fields.orderType.$value,
        $earlyRepaymentTotalAmount:
          operationForm.fields.earlyRepaymentTotalAmount.$value,
        $earlyRepaymentAccountType:
          operationForm.fields.earlyRepaymentAccountType.$value,
        $applicationSource: operationForm.fields.fundingSourceType.$value,
        $order,
        $clientAccount: $selectedClientAccount,
        $registerAccount: $selectedRegisterAccount,
        $openedAccount47423: $openedAccount47423,
        $isGrantParentLoanProduct,
        $isProductLocked: $isLocked,
        $thirdPartyClientId,
      });

    $isOperationPending.on(
      [
        registerEarlyRepaymentOrderFx.pending,
        $unlockRetailLoanProductFxPending,
      ],
      (_, payload) => payload,
    );

    const unlockProductAndExecute = createEvent<void>({ domain });

    // Связка с доменом убрана намеренно, чтобы значение стора не сбрасывалось при Gate.close.
    // Необходимо для корректной работы механизма разблокировки
    const setIsRegisterOrderAfterUnlock = createEvent<boolean>();

    const $isRegisterOrderAfterUnlock = createStore<boolean>(false)
      .on(operationGateOpen, () => false)
      .on(resetOperationData, () => false)
      .on(setIsRegisterOrderAfterUnlock, (_, payload) => payload);

    split({
      clock: operationExecute,
      source: $isNeedOpenAccount47423,
      match: {
        isNeedOpenAccount: Boolean,
        isNotNeedOpenAccount: (value) => !value,
      },
      cases: {
        isNeedOpenAccount: accountOpenFx,
        isNotNeedOpenAccount: accountOpeningSkipped,
      },
    });

    createAction({
      clock: [accountOpeningSkipped, accountOpenFx.done],
      source: operationForm.fields.earlyRepaymentDate.$value,
      target: {
        unlockProductAndExecute,
        setIsRegisterOrderAfterUnlock,
        registerEarlyRepaymentOrderFx,
        setIsKeepLocked: operationModelSetIsKeepLocked, // передаётся из корня, см. Шаг 5
      },
      fn: (
        {
          unlockProductAndExecute,
          setIsRegisterOrderAfterUnlock,
          registerEarlyRepaymentOrderFx,
          setIsKeepLocked,
        },
        earlyRepaymentDate,
      ) => {
        const isNeedToUnlock = isDateBeforeToday(earlyRepaymentDate);

        if (isNeedToUnlock) {
          setIsRegisterOrderAfterUnlock(true);
          unlockProductAndExecute();
        } else {
          setIsKeepLocked(true);
          registerEarlyRepaymentOrderFx();
        }
      },
    });

    sample({
      clock: unlockProductAndExecute,
      fn: () => true,
      target: $isUnlockAndExecutePending,
    });

    sample({
      clock: unlockProductAndExecute,
      target: unlockProduct,
    });

    sample({
      clock: unlockRetailLoanProductFxDone,
      source: $isUnlockAndExecutePending,
      filter: (isUnlockAndExecutePending) => isUnlockAndExecutePending,
      target: registerEarlyRepaymentOrderFx,
    });

    createAction({
      clock: registerEarlyRepaymentOrderFx.doneData,
      source: operationForm.fields.earlyRepaymentDate.$value,
      target: {
        closeOperation: operationFinished,
        checkOnPollingNecessityWithDelay,
      },
      fn: (
        { checkOnPollingNecessityWithDelay, closeOperation },
        earlyRepaymentDate,
        result,
      ) => {
        const requestId = result?.data?.applicationID ?? null;

        closeOperation(requestId);

        if (
          requestId &&
          isDateBeforeOrEqualToday(earlyRepaymentDate)
        ) {
          checkOnPollingNecessityWithDelay(requestId);
        }
      },
    });

    sample({
      clock: operationGateClose,
      source: $isRegisterOrderAfterUnlock,
      filter: (isRegisterOrderAfterUnlock) => !isRegisterOrderAfterUnlock,
      target: unlockProduct,
    });

    sample({
      clock: unlockRetailLoanProductFxFail,
      fn: () => false,
      target: $isUnlockAndExecutePending,
    });

    sample({
      clock: registerEarlyRepaymentOrderFx.fail,
      source: {
        isLocked: $isLocked,
        isRegisterOrderAfterUnlock: $isRegisterOrderAfterUnlock,
      },
      filter: ({ isLocked, isRegisterOrderAfterUnlock }) =>
        Boolean(isLocked && isRegisterOrderAfterUnlock),
      target: [startLockingChecks, resetOperationData],
    });

    return {
      $canGetOrder,
      getOrder,
      registerEarlyRepaymentOrderFx,
    };
  },
);

//

import type { Domain } from 'effector';
import {
  createDomain,
  createEvent,
  createStore,
  restore,
  sample,
} from 'effector';
import { createForm } from 'effector-forms';
import { debounce, or } from 'patronum';
import {
  modelFactory,
  parseFormattedNumber,
} from '@vtb-rt11-acrp/shared';
import type {
  EarlyRepaymentUiOrderDto,
  NewEarlyRepaymentGetOrderUiResponse,
} from '~/shared/api/types';
import { longPollingModel } from '~/shared/lib/longPolling';
import { $clientFullname, $clientId } from '~/entities/client';
import {
  $selectedRetailLoanProduct,
  $selectedRetailLoanProductId,
  $selectedRetailLoanProductId as $productId,
  $selectedRetailLoanProductSystem,
  attachGetOrderEarlyRepaymentFx,
  EarlyRepaymentApplicationStatus as EarlyRepaymentOrderStatus,
} from '~/entities/retail-loan-product';
import { $userId } from '~/entities/user';
import { Operation } from '~/features/operation';
import { attachGetOrdersEarlyRepaymentFx } from '../api';
import { operationFormFieldConfigs } from '../config';
import type { EarlyRepaymentMinMaxDates } from '../types';
import { calculationResultsModelFactory } from './calculationResults';
import { orderRegistrationModelFactory } from './orderRegistration';
import { orderValidationModelFactory } from './orderValidation';
import { ordersModelFactory } from './orders';
import { productDetailsModelFactory } from './productDetails';
import { repaymentSourceModelFactory } from './repaymentSource';

export const earlyRepaymentPageModelFactory = modelFactory(
  ({ parentDomain }: { parentDomain: Domain }) => {
    const domain = createDomain('EarlyRepaymentPage', { parentDomain });

    const operationModel = Operation.retailLoanProductFactory.createModel({
      domain,
      $userId,
      $clientId,
      $productId,
      skipAutoUnlock: true,
      hasAvailabilityChecks: true,
    });

    domain.onCreateStore((s) => s.reset(operationModel.Gate.close));

    const $productNumber = $selectedRetailLoanProduct.map(
      (product) => product?.number ?? null,
    );

    const setPaymentScheduleHasDefaultTypeSwitcher = createEvent<boolean>({
      domain,
    });

    const onLoanDetailsLoaded = createEvent<void>({ domain });

    const setEarlyRepaymentMinMaxDates =
      createEvent<EarlyRepaymentMinMaxDates>({ domain });
    const $earlyRepaymentMinMaxDates = restore(
      setEarlyRepaymentMinMaxDates,
      {},
    );

    const operationForm = createForm({
      domain,
      fields: operationFormFieldConfigs({
        $earlyRepaymentMinMaxDates,
      }),
      validateOn: ['change', 'blur', 'submit'],
    });

    const productDetailsModel = productDetailsModelFactory.createModel({
      domain,
      $userId,
      $clientId,
      $clientFullname,
      $productId,
      $productNumber,
      $selectedRetailLoanProductId,
      $selectedRetailLoanProductSystem,
      operationForm,
      startAvailabilityChecksAfterLock:
        operationModel.startAvailabilityChecksAfterLock,
      availabilityChecksDone: operationModel.availabilityChecksDone,
      availabilityChecksFail: operationModel.availabilityChecksFail,
      setPaymentScheduleHasDefaultTypeSwitcher,
      onLoanDetailsLoaded,
    });

    sample({
      clock: productDetailsModel.$earlyRepaymentMinMaxDates,
      target: setEarlyRepaymentMinMaxDates,
    });

    const repaymentSourceModel = repaymentSourceModelFactory.createModel({
      domain,
      $userId,
      $clientId,
      $productId,
      $lockInfo: operationModel.lockingModel.$lockInfo,
      operationForm,
      $productDetails: productDetailsModel.$productDetails,
      $isNotIndividualType: productDetailsModel.$isNotIndividualType,
    });

    const getOrderEarlyRepaymentFx = attachGetOrderEarlyRepaymentFx({
      $userId,
      $clientId,
      $productId,
      $productNumber,
      $grantTrancheId: operationForm.fields.grantTranche.$value,
      $earlyRepaymentDate: operationForm.fields.earlyRepaymentDate.$value,
      $applicationType: operationForm.fields.orderType.$value,
      $earlyRepaymentTotalAmount:
        operationForm.fields.earlyRepaymentTotalAmount.$value,
      $earlyRepaymentAccountType:
        operationForm.fields.earlyRepaymentAccountType.$value,
      $applicationSource: operationForm.fields.fundingSourceType.$value,
      $isGrantParentLoanProduct: productDetailsModel.$isGrantParentLoanProduct,
      $thirdPartyClientId: repaymentSourceModel.$thirdPartyClientId,
    });

    const $order = createStore<NewEarlyRepaymentGetOrderUiResponse | null>(
      null,
      { domain },
    ).on(getOrderEarlyRepaymentFx.doneData, (_, payload) => payload);

    const $isGetOrderPending = getOrderEarlyRepaymentFx.pending;

    const getOrdersFx = attachGetOrdersEarlyRepaymentFx({
      $userId,
      $clientId,
      $productId,
    });

    const $orders = createStore<EarlyRepaymentUiOrderDto[] | null>(null, {
      domain,
    }).on(getOrdersFx.doneData, (_, payload) => {
      const filteredData = payload?.data?.orders?.filter(
        (order) =>
          (order.status as EarlyRepaymentOrderStatus) ===
            EarlyRepaymentOrderStatus.CREATED ||
          (order.status as EarlyRepaymentOrderStatus) ===
            EarlyRepaymentOrderStatus.PROCESSING,
      );

      return filteredData ?? [];
    });

    const ordersModel = ordersModelFactory.createModel({
      domain,
      $userId,
      $clientId,
      $productId,
      $operationBasis: operationForm.fields.operationBasis.$value,
      $orders,
      getOrdersFx,
    });

    const calculationResultsModel = calculationResultsModelFactory.createModel({
      domain,
      $order,
      $isParentLoanProduct: productDetailsModel.$isParentLoanProduct,
      $isGrantParentLoanProduct: productDetailsModel.$isGrantParentLoanProduct,
      $isGetOrderPending,
      $trancheProductsDetails: productDetailsModel.$trancheProductsDetails,
      operationForm,
    });

    sample({
      clock: setPaymentScheduleHasDefaultTypeSwitcher,
      target:
        calculationResultsModel.paymentScheduleModel.setHasDefaultTypeSwitcher,
    });

    const debouncedEarlyRepaymentDateChanged = debounce({
      source: operationForm.fields.earlyRepaymentDate.set,
      timeout: 500,
    });

    const resetOperationData = createEvent<void>({ domain });
    const resetAfterEarlyRepaymentDateChange = createEvent<void>({ domain });

    const orderValidationModel = orderValidationModelFactory.createModel({
      domain,
      $userId,
      $clientId,
      $productId,
      $productDetails: productDetailsModel.$productDetails,
      $loanDetails: productDetailsModel.$loanDetails,
      $trancheIds: productDetailsModel.$trancheIds,
      $tranchesBaseProductData: productDetailsModel.$tranchesBaseProductData,
      $isParentLoanProduct: productDetailsModel.$isParentLoanProduct,
      $isGrantParentLoanProduct: productDetailsModel.$isGrantParentLoanProduct,
      $isNotIndividualType: productDetailsModel.$isNotIndividualType,
      $selectedRegisterAccountType:
        repaymentSourceModel.$selectedRegisterAccountType,
      $isNeedOpenAccount47423: repaymentSourceModel.$isNeedOpenAccount47423,
      setIsNeedOpenAccount47423Value:
        repaymentSourceModel.setIsNeedOpenAccount47423Value,
      registerCellSelected:
        repaymentSourceModel.registersTableModel.tableModel.selectionModel
          .selectedCells.set,
      operationForm,
      debouncedEarlyRepaymentDateChanged,
      resetAfterEarlyRepaymentDateChange,
      getOrdersFx,
    });

    const orderRegistrationModel = orderRegistrationModelFactory.createModel({
      domain,
      $userId,
      $clientId,
      $productId,
      $productNumber,
      $isGrantParentLoanProduct: productDetailsModel.$isGrantParentLoanProduct,
      $order,
      $selectedClientAccount: repaymentSourceModel.$selectedClientAccount,
      $selectedRegisterAccount: repaymentSourceModel.$selectedRegisterAccount,
      $openedAccount47423: repaymentSourceModel.$openedAccount47423,
      $thirdPartyClientId: repaymentSourceModel.$thirdPartyClientId,
      $isNeedOpenAccount47423: repaymentSourceModel.$isNeedOpenAccount47423,
      accountOpenFx: repaymentSourceModel.accountOpenFx,
      accountOpeningSkipped: repaymentSourceModel.accountOpeningSkipped,
      $isLocked: operationModel.lockingModel.$isLocked,
      $unlockRetailLoanProductFxPending:
        operationModel.lockingModel.unlockRetailLoanProductFx.pending,
      $isUnlockAndExecutePending: operationModel.$isUnlockAndExecutePending,
      unlockProduct: operationModel.lockingModel.unlock,
      unlockRetailLoanProductFxDone:
        operationModel.lockingModel.unlockRetailLoanProductFx.done,
      unlockRetailLoanProductFxFail:
        operationModel.lockingModel.unlockRetailLoanProductFx.fail,
      startLockingChecks: operationModel.lockingModel.startLockingChecks,
      setIsKeepLocked: operationModel.lockingModel.setIsKeepLocked,
      operationExecute: operationModel.execute,
      operationGateOpen: operationModel.Gate.open,
      operationGateClose: operationModel.Gate.close,
      operationFinished: operationModel.finished,
      checkOnPollingNecessityWithDelay:
        longPollingModel.earlyRepaymentModel.checkOnPollingNecessityWithDelay,
      $isOperationPending: operationModel.$isOperationPending,
      operationForm,
      $fundingSourceTypeValid: orderValidationModel.$fundingSourceTypeValid,
      $isOrderParamsValidationInProgress:
        orderValidationModel.$isOrderParamsValidationInProgress,
      $isGetOrderPending,
      $hasValidationError: orderValidationModel.$hasValidationError,
      $isOrderParamsValidated: orderValidationModel.$isOrderParamsValidated,
      resetOperationData,
    });

    operationModel.$isOperationDataPending.on(
      or(
        productDetailsModel.getProductDetailsFx.pending,
        productDetailsModel.getLoanDetailsFx.pending,
      ),
      (_, payload) => payload,
    );

    sample({
      clock: productDetailsModel.$isStateSubsidSourceType,
      target: [
        operationForm.fields.grantTranche.reset,
        operationForm.fields.earlyRepaymentDate.reset,
      ],
    });

    sample({
      clock: onLoanDetailsLoaded,
      fn: () => null,
      target: repaymentSourceModel.clientAccountsTableModel.getDataFx,
    });

    sample({
      clock: {
        isEarlyRepaymentDateValid: operationForm.fields.earlyRepaymentDate.$isValid,
        operationBasis: operationForm.fields.operationBasis.$value.map(Boolean),
        earlyRepaymentDate:
          operationForm.fields.earlyRepaymentDate.$value.map(Boolean),
        orderType: operationForm.fields.orderType.$value.map(Boolean),
        fundingSourceTypeValid: orderValidationModel.$fundingSourceTypeValid,
        earlyRepaymentTotalAmount:
          operationForm.fields.earlyRepaymentTotalAmount.$value.map(Boolean),
        isNeedOpenAccount47423: repaymentSourceModel.$isNeedOpenAccount47423,
        selectionRegisters:
          repaymentSourceModel.registersTableModel.tableModel.selectionModel
            .$selectionData,
        selectionClientAccount: repaymentSourceModel.$selectedClientAccount,
        isValidationInProgress:
          orderValidationModel.$isOrderParamsValidationInProgress,
        isAccount47423OpeningPending:
          repaymentSourceModel.$isAccount47423OpeningPending,
        isGetOrderPending: $isGetOrderPending,
        hasValidationError: orderValidationModel.$hasValidationError,
        isOrderParamValidated: orderValidationModel.$isOrderParamsValidated,
        hasCalculatedResult: calculationResultsModel.$hasCalculatedResult,
      },
      fn: ({
        isEarlyRepaymentDateValid,
        operationBasis,
        earlyRepaymentDate,
        orderType,
        fundingSourceTypeValid,
        earlyRepaymentTotalAmount,
        isNeedOpenAccount47423,
        selectionRegisters,
        selectionClientAccount,
        isValidationInProgress,
        isAccount47423OpeningPending,
        isGetOrderPending,
        hasValidationError,
        isOrderParamValidated,
        hasCalculatedResult,
      }) => {
        const hasAnySelection =
          Boolean(selectionClientAccount) || selectionRegisters.length > 0;
        const shouldHandleAccount =
          isNeedOpenAccount47423 || hasAnySelection;

        return (
          isEarlyRepaymentDateValid &&
          Boolean(operationBasis) &&
          Boolean(earlyRepaymentDate) &&
          Boolean(orderType) &&
          Boolean(fundingSourceTypeValid) &&
          Boolean(earlyRepaymentTotalAmount) &&
          shouldHandleAccount &&
          !isValidationInProgress &&
          !isAccount47423OpeningPending &&
          !isGetOrderPending &&
          !hasValidationError &&
          isOrderParamValidated &&
          hasCalculatedResult
        );
      },
      target: operationModel.$canExecute,
    });

    sample({
      clock: operationForm.fields.earlyRepaymentTotalAmount.set,
      source: {
        earlyRepaymentTotalAmount:
          operationForm.fields.earlyRepaymentTotalAmount.$value,
        subAccountsSum: operationForm.fields.subAccountsSum.$value,
      },
      filter: ({ subAccountsSum, earlyRepaymentTotalAmount }) =>
        subAccountsSum !==
        parseFormattedNumber(earlyRepaymentTotalAmount).toString(),
      target: calculationResultsModel.$hasCalculatedResult.reinit,
    });

    sample({
      clock: resetAfterEarlyRepaymentDateChange,
      target: [
        operationModel.lockingModel.$isKeepLocked.reinit,
        $order.reinit,
        $orders.reinit,
        orderValidationModel.$validationError.reinit,
        calculationResultsModel.paymentScheduleModel.resetData,
        calculationResultsModel.$hasCalculatedResult.reinit,
        repaymentSourceModel.updateRepaymentSourceData,
      ],
    });

    sample({
      clock: orderRegistrationModel.getOrder,
      target: getOrderEarlyRepaymentFx,
    });

    sample({
      clock: getOrderEarlyRepaymentFx.done,
      target: calculationResultsModel.orderCalculated,
    });

    sample({
      clock: [operationModel.Gate.close, resetOperationData],
      target: [
        operationForm.reset,
        $order.reinit,
        $orders.reinit,
        calculationResultsModel.subAccountsTableModel.$rows.reinit,
        calculationResultsModel.paymentScheduleModel.resetData,
        repaymentSourceModel.clientAccountsTableModel.$clientAccounts.reinit,
        repaymentSourceModel.registersTableModel.$registers.reinit,
        repaymentSourceModel.$openedAccount47423.reinit,
        operationModel.lockingModel.$isKeepLocked.reinit,
      ],
    });

    return {
      operationModel,
      operationForm,
      repaymentSourceModel,
      ordersModel,
      calculationResultsModel,
      $earlyRepaymentMinMaxDates,
      $canGetOrder: orderRegistrationModel.$canGetOrder,
      getOrder: orderRegistrationModel.getOrder,
      $isGetOrderPending,
      $orderTypeFieldOptions: productDetailsModel.$orderTypeFieldOptions,
      $grantTrancheFieldOptions: productDetailsModel.$grantTrancheFieldOptions,
      $fundingSourceTypeFieldOptions:
        productDetailsModel.$fundingSourceTypeFieldOptions,
      hasAccountOperationsOnEarlyRepaymentDateWarningVisibility:
        orderValidationModel.hasAccountOperationsOnEarlyRepaymentDateWarningVisibility,
      $isGrantParentLoanProduct: productDetailsModel.$isGrantParentLoanProduct,
      $isOrderParamsValidationInProgress:
        orderValidationModel.$isOrderParamsValidationInProgress,
      $isEarlyRepaymentDateDisabled:
        orderValidationModel.$isEarlyRepaymentDateDisabled,
      $hasValidationError: orderValidationModel.$hasValidationError,
      $validationError: orderValidationModel.$validationError,
      $isNotIndividualType: productDetailsModel.$isNotIndividualType,
    };
  },
);

//

import type { Domain, EventCallable, Store } from 'effector';
import { createEvent, createStore, restore, sample } from 'effector';
import { createAction } from 'effector-action';
import type { Form } from 'effector-forms';
import { not } from 'patronum';
import type { SelectFieldOption } from '@vtb-rt11-acrp/shared';
import { modelFactory } from '@vtb-rt11-acrp/shared';
import type {
  DetailDataResponse,
  NewArrangementDetailResponseDto,
  ProdProfileLoanDetailsResponse,
} from '~/shared/api/types';
import {
  getProductTrancheRelationship,
  RetailLoanProductFundingSourceType,
  validateRetailLoanProductStatusOnActive,
} from '~/entities/retail-loan-product';
import {
  attachGetFullArrangementDetailFx,
  attachGetLoanDetailsFx,
  attachGetRetailLoanProductDetailsFx,
  attachGetTrancheProductsDetailsFx,
} from '../../api';
import {
  earlyRepaymentOrderTypeOptions,
  earlyRepaymentOrderTypeOptionsBasic,
  fundingSourceTypeOptions,
} from '../../constants';
import {
  buildLoanDetailsCheckResult,
  buildTrancheSelectOptions,
  extractTrancheIdsFromProductDetails,
  isMilitaryMortgage,
  isPlanConditionTypeIndividual,
  mapTranchesBaseProductData,
  validateOnEmptyProductTranches,
  validateProductTranches,
} from '../../lib';
import type {
  EarlyRepaymentMinMaxDates,
  OperationFormFields,
  TrancheDetailsReturnType,
} from '../../types';

interface Params {
  domain: Domain;
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
  $clientFullname: Store<string>;
  $productId: Store<string | null>;
  $productNumber: Store<string | null>;
  $selectedRetailLoanProductId: Store<string | null>;
  $selectedRetailLoanProductSystem: Store<string | null>;
  operationForm: Form<OperationFormFields>;
  startAvailabilityChecksAfterLock: EventCallable<void>;
  availabilityChecksDone: EventCallable<void>;
  availabilityChecksFail: EventCallable<string>;
  setPaymentScheduleHasDefaultTypeSwitcher: EventCallable<boolean>;
  onLoanDetailsLoaded: EventCallable<void>;
}

export const productDetailsModelFactory = modelFactory(
  ({
    domain,
    $userId,
    $clientId,
    $clientFullname,
    $productId,
    $productNumber,
    $selectedRetailLoanProductId,
    $selectedRetailLoanProductSystem,
    operationForm,
    startAvailabilityChecksAfterLock,
    availabilityChecksDone,
    availabilityChecksFail,
    setPaymentScheduleHasDefaultTypeSwitcher,
    onLoanDetailsLoaded,
  }: Params) => {
    const setIsParentLoanProduct = createEvent<boolean>({ domain });
    const $isParentLoanProduct = restore(setIsParentLoanProduct, false);

    const setIsGrantParentLoanProduct = createEvent<boolean>({ domain });
    const $isGrantParentLoanProduct = restore(
      setIsGrantParentLoanProduct,
      false,
    );

    const setEarlyRepaymentMinMaxDates =
      createEvent<EarlyRepaymentMinMaxDates>({ domain });
    const $earlyRepaymentMinMaxDates = restore(
      setEarlyRepaymentMinMaxDates,
      {},
    );
    const setOrderTypeFieldOptions = createEvent<SelectFieldOption[]>({
      domain,
    });
    const $orderTypeFieldOptions = restore(
      setOrderTypeFieldOptions,
      earlyRepaymentOrderTypeOptions,
    );

    const setGrantTrancheFieldOptions = createEvent<SelectFieldOption[]>({
      domain,
    });
    const $grantTrancheFieldOptions = createStore<SelectFieldOption[]>(
      [],
      { domain },
    ).on(setGrantTrancheFieldOptions, (_, payload) => payload);

    const setFundingSourceTypeFieldOptions = createEvent<SelectFieldOption[]>({
      domain,
    });
    const $fundingSourceTypeFieldOptions = createStore<SelectFieldOption[]>(
      fundingSourceTypeOptions,
      { domain },
    ).on(setFundingSourceTypeFieldOptions, (_, payload) => payload);

    const getProductDetailsFx = attachGetRetailLoanProductDetailsFx({
      $userId,
      $clientId,
      $productId,
    });

    const getArrangementDetailFx = attachGetFullArrangementDetailFx({
      $userId,
      $clientId,
      $clientFullname,
      $productId: $selectedRetailLoanProductId,
      $productSystem: $selectedRetailLoanProductSystem,
    });

    const $productDetails = createStore<DetailDataResponse | null>(null, {
      domain,
    }).on(getProductDetailsFx.doneData, (_, payload) => payload ?? []);

    const $arrangementDetails =
      createStore<NewArrangementDetailResponseDto | null>(null, {
        domain,
      }).on(getArrangementDetailFx.doneData, (_, payload) => payload ?? null);

    const $isStateSubsidSourceType =
      operationForm.fields.fundingSourceType.$value.map(
        (data) =>
          data === (RetailLoanProductFundingSourceType.STATE_SUBSID as string),
      );

    const $isNotIndividualType = not(
      $arrangementDetails.map(isPlanConditionTypeIndividual),
    );

    const getTrancheProductsDetailsFx = attachGetTrancheProductsDetailsFx({
      $userId,
      $clientId,
    });

    const $trancheProductsDetails = createStore<
      TrancheDetailsReturnType[] | null
    >(null, { domain }).on(
      getTrancheProductsDetailsFx.doneData,
      (_, payload) => payload ?? [],
    );

    const $trancheIds = $trancheProductsDetails.map(
      (tranches) => tranches?.map((tranche) => tranche.id) ?? [],
    );

    const getLoanDetailsFx = attachGetLoanDetailsFx({
      $userId,
      $clientId,
      $productNumber,
    });

    const $loanDetails = createStore<ProdProfileLoanDetailsResponse | null>(
      null,
      { domain },
    ).on(getLoanDetailsFx.doneData, (_, payload) => payload ?? null);

    const $tranchesBaseProductData = $trancheProductsDetails.map(
      mapTranchesBaseProductData,
    );

    sample({
      clock: startAvailabilityChecksAfterLock,
      target: [getProductDetailsFx, getArrangementDetailFx],
    });

    sample({
      clock: getProductDetailsFx.fail,
      target: availabilityChecksFail.prepend(
        () => 'Не удалось получить информацию о ЭКП',
      ),
    });

    createAction({
      clock: getProductDetailsFx.doneData,
      source: $productId,
      target: {
        availabilityChecksFail,
        getLoanDetailsFx,
        getTrancheProductsDetailsFx,
        setIsParentLoanProduct,
        setIsGrantParentLoanProduct,
        setPaymentScheduleHasDefaultTypeSwitcher,
        setOrderTypeFieldOptions,
      },
      fn: (
        {
          availabilityChecksFail,
          getLoanDetailsFx,
          getTrancheProductsDetailsFx,
          setIsParentLoanProduct,
          setIsGrantParentLoanProduct,
          setPaymentScheduleHasDefaultTypeSwitcher,
          setOrderTypeFieldOptions,
        },
        productId,
        productDetails,
      ) => {
        const activeStatusError =
          validateRetailLoanProductStatusOnActive(productDetails);
        const productTrancheRelationship = getProductTrancheRelationship({
          productId,
          productDetails,
        });

        let error: string | undefined;

        if (productTrancheRelationship.isTranche) {
          error =
            'Выполнение операции невозможно. Экземпляр кредитного продукта не должен быть траншем.';
        } else if (productTrancheRelationship.isParentLoanProduct) {
          setIsParentLoanProduct(true);
          setPaymentScheduleHasDefaultTypeSwitcher(false);

          if (productTrancheRelationship.isGrantParentLoanProduct) {
            setIsGrantParentLoanProduct(true);
          }

          const emptyProductTranchesError =
            validateOnEmptyProductTranches(productDetails);

          error = activeStatusError || emptyProductTranchesError;
        } else {
          error = activeStatusError;
        }

        if (error) {
          availabilityChecksFail(error);
        } else if (productTrancheRelationship.isParentLoanProduct) {
          const trancheIds =
            extractTrancheIdsFromProductDetails(productDetails);
          getTrancheProductsDetailsFx(trancheIds);
        } else {
          getLoanDetailsFx();
        }

        if (isMilitaryMortgage(productDetails)) {
          setOrderTypeFieldOptions(earlyRepaymentOrderTypeOptionsBasic);
        }
      },
    });

    sample({
      clock: getTrancheProductsDetailsFx.fail,
      target: availabilityChecksFail.prepend(
        () =>
          'Не удалось получить детальную информацию о траншах кредитного договора',
      ),
    });

    createAction({
      clock: getTrancheProductsDetailsFx.doneData,
      target: {
        availabilityChecksFail,
        getLoanDetailsFx,
      },
      fn: ({ availabilityChecksFail, getLoanDetailsFx }, trancheProductsDetails) => {
        const error = validateProductTranches(trancheProductsDetails);

        if (error) {
          availabilityChecksFail(error);
        } else {
          getLoanDetailsFx();
        }
      },
    });

    sample({
      clock: getLoanDetailsFx.fail,
      target: availabilityChecksFail.prepend(
        () => 'Не удалось получить информацию о кредитном договоре',
      ),
    });

    sample({
      clock: getLoanDetailsFx.done,
      target: onLoanDetailsLoaded,
    });

    sample({
      clock: $isStateSubsidSourceType,
      source: {
        trancheProductsDetails: $trancheProductsDetails,
        isGrantParentLoanProduct: $isGrantParentLoanProduct,
      },
      filter: ({ isGrantParentLoanProduct }) => isGrantParentLoanProduct,
      fn: ({ trancheProductsDetails }, isStateSubsidSourceType) =>
        buildTrancheSelectOptions(
          trancheProductsDetails,
          isStateSubsidSourceType,
        ),
      target: setGrantTrancheFieldOptions,
    });

    createAction({
      clock: getLoanDetailsFx.done,
      source: {
        isParentLoanProduct: $isParentLoanProduct,
        isGrantParentLoanProduct: $isGrantParentLoanProduct,
        loanDetails: $loanDetails,
        trancheProductsDetails: $trancheProductsDetails,
        productDetails: $productDetails,
      },
      target: {
        setEarlyRepaymentMinMaxDates,
        setGrantTrancheFieldOptions,
        setFundingSourceTypeFieldOptions,
        availabilityChecksDone,
      },
      fn: (
        {
          setEarlyRepaymentMinMaxDates,
          setFundingSourceTypeFieldOptions,
          setGrantTrancheFieldOptions,
          availabilityChecksDone,
        },
        {
          isParentLoanProduct,
          isGrantParentLoanProduct,
          loanDetails,
          trancheProductsDetails,
          productDetails,
        },
      ) => {
        const result = buildLoanDetailsCheckResult({
          isParentLoanProduct,
          isGrantParentLoanProduct,
          loanDetails,
          trancheProductsDetails,
          productDetails,
        });

        if (result.grantTrancheFieldOptions) {
          setGrantTrancheFieldOptions(result.grantTrancheFieldOptions);
        }

        if (result.fundingSourceTypeFieldOptions) {
          setFundingSourceTypeFieldOptions(
            result.fundingSourceTypeFieldOptions,
          );
        }

        setEarlyRepaymentMinMaxDates(result.earlyRepaymentMinMaxDates);
        availabilityChecksDone();
      },
    });

    return {
      $isParentLoanProduct,
      $isGrantParentLoanProduct,
      $earlyRepaymentMinMaxDates,
      $orderTypeFieldOptions,
      $grantTrancheFieldOptions,
      $fundingSourceTypeFieldOptions,
      $productDetails,
      $arrangementDetails,
      $trancheProductsDetails,
      $trancheIds,
      $loanDetails,
      $tranchesBaseProductData,
      $isStateSubsidSourceType,
      $isNotIndividualType,
      getProductDetailsFx,
      getLoanDetailsFx,
    };
  },
);

//

import type { Domain, EventCallable, Store } from 'effector';
import {
  combine,
  createEffect,
  createEvent,
  createStore,
  sample,
} from 'effector';
import { createAction } from 'effector-action';
import type { Form } from 'effector-forms';
import { and, or } from 'patronum';
import { createVisibilityToggle, modelFactory } from '@vtb-rt11-acrp/shared';
import type {
  DetailDataResponse,
  NewRequirementsListResponse,
  ProdProfileLoanDetailsResponse,
  RepaymentRequirementsLineResponseDto,
} from '~/shared/api/types';
import {
  attachGetAccountOperationsFx,
  attachGetRepaymentRequirementsFx,
  attachGetRepaymentRequirementsLineFx,
} from '../../api';
import {
  parseShortDateToDate,
  validateAllAccountOperations,
  validateAllProductDates,
  validateAllRepaymentRequirements,
} from '../../lib';
import type { TrancheBaseProductItem } from '../../lib';
import type {
  OperationFormFields,
  ValidateOrderParamsFxParams,
} from '../../types';

interface Params {
  domain: Domain;
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
  $productId: Store<string | null>;
  $productDetails: Store<DetailDataResponse | null>;
  $loanDetails: Store<ProdProfileLoanDetailsResponse | null>;
  $trancheIds: Store<string[]>;
  $tranchesBaseProductData: Store<TrancheBaseProductItem[]>;
  $isParentLoanProduct: Store<boolean>;
  $isGrantParentLoanProduct: Store<boolean>;
  $isNotIndividualType: Store<boolean>;
  $selectedRegisterAccountType: Store<string>;
  $isNeedOpenAccount47423: Store<boolean>;
  setIsNeedOpenAccount47423Value: EventCallable<boolean>;
  registerCellSelected: EventCallable<unknown>;
  operationForm: Form<OperationFormFields>;
  debouncedEarlyRepaymentDateChanged: EventCallable<unknown>;
  resetAfterEarlyRepaymentDateChange: EventCallable<void>;
  getOrdersFx: () => Promise<unknown>;
}

export const orderValidationModelFactory = modelFactory(
  ({
    domain,
    $userId,
    $clientId,
    $productId,
    $productDetails,
    $loanDetails,
    $trancheIds,
    $tranchesBaseProductData,
    $isParentLoanProduct,
    $isGrantParentLoanProduct,
    $isNotIndividualType,
    $selectedRegisterAccountType,
    $isNeedOpenAccount47423,
    setIsNeedOpenAccount47423Value,
    registerCellSelected,
    operationForm,
    debouncedEarlyRepaymentDateChanged,
    resetAfterEarlyRepaymentDateChange,
    getOrdersFx,
  }: Params) => {
    const hasAccountOperationsOnEarlyRepaymentDateWarningVisibility =
      createVisibilityToggle({
        domain,
        initial: false,
      });

    const getRepaymentRequirementsFx = attachGetRepaymentRequirementsFx({
      $clientId,
      $productId,
      $earlyRepaymentDate: operationForm.fields.earlyRepaymentDate.$value,
    });

    const $requirements =
      createStore<NewRequirementsListResponse | null>(null, { domain }).on(
        getRepaymentRequirementsFx.doneData,
        (_, payload) => payload ?? null,
      );

    const getRepaymentRequirementsLineFx =
      attachGetRepaymentRequirementsLineFx({
        $userId,
        $clientId,
        $productId,
        $operationDate: operationForm.fields.earlyRepaymentDate.$value,
        $productDetails,
      });

    const $requirementsLine =
      createStore<RepaymentRequirementsLineResponseDto | null>(null, {
        domain,
      }).on(
        getRepaymentRequirementsLineFx.doneData,
        (_, payload) => payload ?? null,
      );

    const getAccountOperationsFx = attachGetAccountOperationsFx({
      $clientId,
      $earlyRepaymentDate: operationForm.fields.earlyRepaymentDate.$value,
    });

    const validateOrderParams = createEvent<void>({ domain });
    const validateOrderParamsFx = createEffect(
      async ({
        productId,
        trancheIds,
        grantTrancheId,
        tranchesBaseProductData,
        isParentLoanProduct,
        isGrantParentLoanProduct,
        earlyRepaymentDate,
        loanDetails,
        selectedRegisterType,
        isNeedOpenAccount47423,
      }: ValidateOrderParamsFxParams) => {
        const productsDatesValidationResult = validateAllProductDates({
          isGrantParentLoanProduct,
          isParentLoanProduct,
          grantTrancheId,
          tranchesBaseProductData,
          loanDetails,
          earlyRepaymentDate,
        });

        if (!productsDatesValidationResult.valid) {
          throw new Error(productsDatesValidationResult.error);
        }

        // Проверяем наличие заявок на ЧДП/ПДП в процессе
        const orders = await getOrdersFx().then(
          (res: any) =>
            res?.data?.orders?.filter(
              (order: { status: string }) =>
                order.status === 'CREATED' ||
                order.status === 'PROCESSING',
            ) ?? [],
        );

        if (orders.length > 0) {
          throw new Error(
            'По договору есть неотмененные заявки позднее текущей даты. Для отмены заявки на исполнении поле "Основание операции" является обязательным для заполнения.',
          );
        }

        // Проверяем наличие требований
        const requirements = isParentLoanProduct
          ? null
          : await getRepaymentRequirementsFx();
        const requirementsLine = isParentLoanProduct
          ? await getRepaymentRequirementsLineFx()
          : null;

        const requirementsValidationResult = validateAllRepaymentRequirements({
          isParentLoanProduct,
          requirements,
          requirementsLine,
          selectedRegisterType,
          isNeedOpenAccount47423,
        });

        if (!requirementsValidationResult.valid) {
          throw new Error(requirementsValidationResult.error);
        }

        // Проверяем продуктовые операции
        const {
          validationResult: accountOperationsValidationResult,
          foundAccountOperationOnEarlyRepaymentDate,
        } = await validateAllAccountOperations({
          productId,
          trancheIds,
          grantTrancheId,
          isGrantParentLoanProduct,
          isParentLoanProduct,
          earlyRepaymentDate,
          getAccountOperations: (id) => getAccountOperationsFx(id),
        });

        if (!accountOperationsValidationResult.valid) {
          throw new Error(accountOperationsValidationResult.error);
        }

        return {
          foundAccountOperationOnEarlyRepaymentDate,
        };
      },
    );

    const $isOrderParamsValidationInProgress = validateOrderParamsFx.pending;

    const $isEarlyRepaymentDateDisabled = or(
      $isOrderParamsValidationInProgress,
      and($isGrantParentLoanProduct, not(operationForm.fields.grantTranche.$value)),
    );

    const setValidationError = createEvent<string>({ domain });
    const $validationError = createStore<string>('', { domain })
      .on(validateOrderParamsFx.failData, (_, payload) => payload.message)
      .on(setValidationError, (_, payload) => payload);

    const $hasValidationError = $validationError.map(Boolean);

    const setIsOrderParamsValidated = createEvent<boolean>({ domain });
    const $isOrderParamsValidated = createStore<boolean>(false, { domain })
      .on(validateOrderParamsFx, () => false)
      .on(validateOrderParamsFx.done, () => true)
      .on(setIsOrderParamsValidated, (_, payload) => payload);

    const $fundingSourceTypeValid = combine(
      {
        isLegalEntity: $isNotIndividualType,
        hasValue: operationForm.fields.fundingSourceType.$value.map(Boolean),
      },
      ({ isLegalEntity, hasValue }) => !isLegalEntity || hasValue,
    );


    const setEarlyRepaymentDateLastValue = createEvent<Date | null>({
      domain,
    });
    const $earlyRepaymentDateLastValue = createStore<Date | null>(null, {
      domain,
    }).on(setEarlyRepaymentDateLastValue, (_, payload) => payload);

    createAction({
      clock: debouncedEarlyRepaymentDateChanged,
      source: {
        isValid: operationForm.fields.earlyRepaymentDate.$isValid,
        currentEarlyRepaymentDate:
          operationForm.fields.earlyRepaymentDate.$value.map(
            parseShortDateToDate,
          ),
        previousEarlyRepaymentDate: $earlyRepaymentDateLastValue,
        productId: $productId,
        trancheIds: $trancheIds,
        grantTrancheId: operationForm.fields.grantTranche.$value,
        tranchesBaseProductData: $tranchesBaseProductData,
        isParentLoanProduct: $isParentLoanProduct,
        isGrantParentLoanProduct: $isGrantParentLoanProduct,
        loanDetails: $loanDetails,
        selectedRegisterType: $selectedRegisterAccountType,
        isNeedOpenAccount47423: $isNeedOpenAccount47423,
      },
      target: {
        validateOrderParamsFx,
        resetAfterEarlyRepaymentDateChange,
        setEarlyRepaymentDateLastValue,
      },
      fn: (
        {
          validateOrderParamsFx,
          resetAfterEarlyRepaymentDateChange,
          setEarlyRepaymentDateLastValue,
        },
        {
          isValid,
          currentEarlyRepaymentDate,
          previousEarlyRepaymentDate,
          productId,
          trancheIds,
          grantTrancheId,
          tranchesBaseProductData,
          isParentLoanProduct,
          isGrantParentLoanProduct,
          loanDetails,
          selectedRegisterType,
          isNeedOpenAccount47423,
        },
      ) => {
        const isEarlyRepaymentDateChanged =
          isValid &&
          currentEarlyRepaymentDate.getTime() !==
            previousEarlyRepaymentDate?.getTime();

        if (isEarlyRepaymentDateChanged) {
          resetAfterEarlyRepaymentDateChange();
          setEarlyRepaymentDateLastValue(currentEarlyRepaymentDate);

          validateOrderParamsFx({
            productId,
            trancheIds,
            grantTrancheId,
            tranchesBaseProductData,
            isParentLoanProduct,
            isGrantParentLoanProduct,
            earlyRepaymentDate: currentEarlyRepaymentDate,
            loanDetails,
            selectedRegisterType,
            isNeedOpenAccount47423,
          });
        }
      },
    });

    sample({
      clock: operationForm.fields.grantTranche.set,
      source: {
        earlyRepaymentDate: operationForm.fields.earlyRepaymentDate.$value,
        isEarlyRepaymentDateValid:
          operationForm.fields.earlyRepaymentDate.$isValid,
      },
      filter: ({ earlyRepaymentDate, isEarlyRepaymentDateValid }) =>
        Boolean(earlyRepaymentDate && isEarlyRepaymentDateValid),
      target: validateOrderParams,
    });

    sample({
      clock: validateOrderParams,
      source: {
        earlyRepaymentDate:
          operationForm.fields.earlyRepaymentDate.$value.map(
            parseShortDateToDate,
          ),
        productId: $productId,
        trancheIds: $trancheIds,
        grantTrancheId: operationForm.fields.grantTranche.$value,
        tranchesBaseProductData: $tranchesBaseProductData,
        isParentLoanProduct: $isParentLoanProduct,
        isGrantParentLoanProduct: $isGrantParentLoanProduct,
        loanDetails: $loanDetails,
        selectedRegisterType: $selectedRegisterAccountType,
        isNeedOpenAccount47423: $isNeedOpenAccount47423,
      },
      target: validateOrderParamsFx,
    });

    sample({
      clock: validateOrderParamsFx.doneData,
      filter: ({ foundAccountOperationOnEarlyRepaymentDate }) =>
        foundAccountOperationOnEarlyRepaymentDate,
      target: hasAccountOperationsOnEarlyRepaymentDateWarningVisibility.show,
    });

    createAction({
      clock: [setIsNeedOpenAccount47423Value, registerCellSelected],
      source: {
        isParentLoanProduct: $isParentLoanProduct,
        requirements: $requirements,
        requirementsLine: $requirementsLine,
        selectedRegisterType: $selectedRegisterAccountType,
        isNeedOpenAccount47423: $isNeedOpenAccount47423,
      },
      target: setValidationError,
      fn: (
        { setValidationError },
        {
          isParentLoanProduct,
          requirements,
          requirementsLine,
          selectedRegisterType,
          isNeedOpenAccount47423,
        },
      ) => {
        const requirementsValidationResult = validateAllRepaymentRequirements({
          isParentLoanProduct,
          requirements,
          requirementsLine,
          selectedRegisterType,
          isNeedOpenAccount47423,
        });

        if (!requirementsValidationResult.valid) {
          setValidationError(requirementsValidationResult.error);
        }
      },
    });

    return {
      hasAccountOperationsOnEarlyRepaymentDateWarningVisibility,
      $isOrderParamsValidationInProgress,
      $isEarlyRepaymentDateDisabled,
      $validationError,
      $hasValidationError,
      $isOrderParamsValidated,
      $fundingSourceTypeValid,
    };
  },
);





