 // 1. Производный стор: можно ли запускать расчёт на текущей вкладке
const $canCalculateSchedule = combine(
  {
    isSimpleLoan: trancheStructureModel.$isSimpleLoan,
    productWithDetailsAndOperations:
      trancheStructureModel.$productWithDetailsAndOperations,
    ignoreForCalculationId: tranchesStateModel.$ignoreForCalculationId,
  },
  ({ isSimpleLoan, productWithDetailsAndOperations, ignoreForCalculationId }) => {
    if (isSimpleLoan) {
      return true;
    }

    const tranches =
      productWithDetailsAndOperations?.baseProductInfoList.filter(
        (item) => !item.isParent,
      ) ?? [];

    return tranches.some((tranche) => !ignoreForCalculationId[tranche.id]);
  },
);

// 2. Синхронизируем с кнопкой «Сформировать» (operationModel.$canExecute)
sample({
  clock: $canCalculateSchedule,
  target: operationModel.$canExecute,
});

// 3. Используем этот же стор как filter при нажатии кнопки
sample({
  clock: operationModel.execute,
  filter: $canCalculateSchedule,
  target: condition({
    if: trancheStructureModel.$isSimpleLoan,
    then: operationForm.submit,
    else: findAggregatePaymentScheduleInitialPlanFx,
  }),
});
