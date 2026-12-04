export const getMappedTrancheTabs = (
  data: ProductWithDetailsAndOperations | null,
): TrancheTabItem[] => {
  const detailsData = data?.detailsData ?? [];
  const baseProductInfoList = data?.baseProductInfoList ?? [];

  const pairedItems = detailsData.map((detail, index) => ({
    detail,
    baseInfo: baseProductInfoList[index],
  }));

  pairedItems.sort((a, b) => {
    const aIsParent = Boolean(a.baseInfo?.isParent);
    const bIsParent = Boolean(b.baseInfo?.isParent);

    if (!aIsParent && !bIsParent) {
      const aTime = a.detail.retailLoanProductInstance?.lifeSpan?.issueTime ?? '';
      const bTime = b.detail.retailLoanProductInstance?.lifeSpan?.issueTime ?? '';

      return aTime.localeCompare(bTime);
    }

    if (aIsParent) return 1;
    if (bIsParent) return -1;

    return 0;
  });

  return pairedItems.map(({ detail, baseInfo }) => {
    const isParent = Boolean(baseInfo?.isParent);
    const suffix = isParent ? AGGREGATED_SCHEDULE_SUFFIX : '';
    const productNumber =
      detail.retailLoanProductInstance?.number ??
      baseInfo?.id ??
      UNKNOWN_PRODUCT_LABEL;

    return {
      id: ensureDefined(baseInfo?.id),
      content: `${productNumber}${suffix}`,
    };
  });
};
