export const attachGetFullArrangementDetailFx = ({
  $userId,
  $clientId,
  $clientFullname,
  $productId,
  $productSystem,
}: Params): Effect<void, NewArrangementDetailResponseDto | null> => {
  const $date = createStore(getCurrentMoscowDateString());
  const $additionalAgreementId = createStore<string | null>(null);
  const $additionalAgreementType = createStore(ArrangementType.PLAN_CONDITION);
  const $additionalAgreementSystem = createStore(RisCode.PPCF);

  const getArrangementsListFx = attachGetArrangementsListFx({
    $userId,
    $clientId,
    $productId,
    $date,
  });

  const getArrangementDetailFx = attachGetArrangementDetailFx({
    $userId,
    $clientId,
    $clientFullname,
    $productId,
    $productSystem,
    $additionalAgreementId,
    $additionalAgreementType,
    $additionalAgreementSystem,
  });

  // Записываем найденный ID в стор сразу после успеха первого эффекта
  $additionalAgreementId.on(getArrangementsListFx.doneData, (_, list) => {
    return (
      list.data?.retailLoanProductInstance?.arrangements?.find(
        (item) => item.type === ArrangementType.PLAN_CONDITION
      )?.id ?? null
    );
  });

  return createEffect(async () => {
    const arrangementsList = await getArrangementsListFx(undefined);

    const additionalAgreementId =
      arrangementsList.data?.retailLoanProductInstance?.arrangements?.find(
        (item) => item.type === ArrangementType.PLAN_CONDITION
      )?.id ?? null;

    if (!additionalAgreementId) return null;

    // К этому моменту $additionalAgreementId уже обновился через .on()
    return await getArrangementDetailFx(undefined);
  });
};

jj
