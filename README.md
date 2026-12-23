export const RetailLoanProductPaymentSchedule = modelView(
  retailLoanProductPaymentScheduleModelFactory,
  ({ model, containerActionsId, shouldLimitHeight = false }) => {
    const hasDefaultTypeSwitcher = useUnit(model.$hasDefaultTypeSwitcher);
    // Остальные useUnit, которые у вас выше в компоненте (isPaymentScheduleDate, hasInfo, rowsCount и т.д.)

    const tableModel = isPaymentScheduleDate
      ? model.paymentScheduleByDateModel.tableModel
      : model.paymentScheduleBySubAccountsModel.tableModel;

    return (
      <>
        {hasDefaultTypeSwitcher && (
          <Row>
            <div />
            <FillWidthSpacer />
            <PaymentScheduleTypeSwitcher model={model} />
          </Row>
        )}

        {hasInfo && (
          <DataGrid
            items={infoDataGridItems}
            withSkeletons
            loading={isDataPending}
          />
        )}

        <S.TableContainer
          $rowsCount={rowsCount}
          $shouldLimitHeight={shouldLimitHeight}
        >
          <DataTable.View
            model={tableModel}
            customControlsContainerId={containerActionsId}
          />
        </S.TableContainer>
      </>
    );
  }
);

//

interface TableContainerProps {
  $rowsCount: number;
  $shouldLimitHeight: boolean;
}

export const TableContainer = styled.div<TableContainerProps>`
  min-height: 0;
  height: ${(p) =>
    p.$shouldLimitHeight && p.$rowsCount >= MAX_ROWS_LENGTH ? '518px' : 'auto'};
`;
