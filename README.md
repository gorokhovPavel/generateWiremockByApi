const isAdd = editOperation === DataTableV2RowOperation.ADD;

const retailLoanInterestRateBenefits = rateBenefits.map(
  ({ id, name, status, subType, type, value, periodType, startDate, endDate }) => ({
    id: isAdd ? undefined : id,
    name,
    status,
    subType,
    type,
    periodType: periodType ? periodType : undefined,
    value: value ? parseFloat(value as unknown as string) : undefined,
    startDate: startDate ? startDate : isAdd ? undefined : null,
    endDate: endDate ? endDate : isAdd ? undefined : null,
  })
);

//

const retailLoanInterestRate = removeUndefined({
  number: hasNewRateBenefits ? undefined : editedInterestRate?.number ?? undefined,
  startDate: editedInterestRate?.startDate ?? undefined,
  endDate: editedInterestRate?.endDate ?? undefined,
  // строки 65–79 оставляешь без изменений
  retailLoanInterestRateBenefits,
});
