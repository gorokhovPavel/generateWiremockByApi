
const newRateBenefits = rateBenefits.filter((row) => !row.id);

const getBenefitDate = (field: 'startDate' | 'endDate') => {
  if (!newRateBenefits.length) return undefined;

  return newRateBenefits.find((row) => row[field])?.[field] ?? editedInterestRate?.[field];
};

const startDate = getBenefitDate('startDate');
const endDate = getBenefitDate('endDate');
