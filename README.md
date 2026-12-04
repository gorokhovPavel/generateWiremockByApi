import type { Domain, Store } from 'effector';
import { createEvent, createStore, sample } from 'effector';
import { createForm } from 'effector-forms';
import { DataTable, getDateApiString, isDefined, modelFactory, normalizeFloatNumber } from '@vtb-rtll-acrp/shared';
import type { RetailLoanProductInstanceRateArrangementDto } from '~/shared/api/types';

import { interestRateFormFieldConfigs, interestRatesTableColumnConfigs } from '../config';
import type { InterestRateFormFields, InterestRatesTableRow } from '../types';

interface Params {
  domain: Domain;
  $issueTime: Store<string | null>;
  $expirationTime: Store<string | null>;
}

const mapRowsToRateArrangement = (
  rows: InterestRatesTableRow[],
): RetailLoanProductInstanceRateArrangementDto[] =>
  rows.map((item) => ({
    currentValue: normalizeFloatNumber(Number(item.interestRate)),
    date: getDateApiString(item.startDate ?? ''),
  }));

export const interestRatesModelFactory = modelFactory(({ domain, $issueTime, $expirationTime }: Params) => {
  const $rateArrangement = createStore<RetailLoanProductInstanceRateArrangementDto[]>([], { domain });
  const setTableRows = createEvent<InterestRatesTableRow[]>({ domain });

  const $operationRowData = createStore<InterestRatesTableRow | null>(null, { domain });
  const $tableRows = createStore<InterestRatesTableRow[] | null>(null, { domain });

  const tableRowDataForm = createForm<InterestRateFormFields>({
    domain,
    fields: interestRateFormFieldConfigs({
      $selectedRowId: $operationRowData.map((data) => data?.id ?? null),
      $rows: $tableRows,
      $issueTime,
      $expirationTime,
    }),
    validateOn: ['change', 'blur', 'submit'],
  });

  const tableModel = DataTable.factory.createModel({
    id: 'retail-loan-product:payment-schedule-modeling:interest-rates',
    domain,
    columnConfigs: interestRatesTableColumnConfigs,
    hasAddControl: true,
    hasRowActions: true,
    hasUpdateControl: false,
    selectedCellDataVisible: false,
    rowOperationConfig: {
      titles: {
        add: 'Добавление процентной ставки',
        edit: 'Изменение процентной ставки',
      },
      form: tableRowDataForm,
    },
  });

  sample({
    clock: tableModel.rowOperationsModel.$operationRowData,
    fn: (payload): InterestRatesTableRow | null =>
      payload
        ? {
            id: String(payload.id ?? ''),
            startDate: payload.startDate ? String(payload.startDate) : undefined,
            interestRate: payload.interestRate ? String(payload.interestRate) : undefined,
          }
        : null,
    target: $operationRowData,
  });

  sample({
    clock: setTableRows,
    target: tableModel.$rows,
  });

  sample({
    source: tableModel.$rows,
    filter: isDefined,
    fn: mapRowsToRateArrangement,
    target: $rateArrangement,
  });

  return {
    tableModel,
    tableRowDataForm,
    $rateArrangement,
    setTableRows,
  };
});
