import type { ChangeEvent } from 'react';
import React from 'react';
import { useUnit } from 'effector-react';
import { useForm } from 'effector-forms';
import {
  Button,
  CheckboxField,
  Column,
  DataTable,
  DateField,
  InputField,
  modelView,
  NumberField,
  SelectField,
  Text,
} from '@vtb-rtll-acrp/shared';
import { GridRow } from '~/shared/ui/general';

import {
  retailLoanProductDateShiftOptions,
  retailLoanProductRepaymentPeriodicityOptions,
  retailLoanProductRepaymentTypeOptions,
  retailLoanProductTypeOptions,
} from '~/entities/retail-loan-product';

import { retailLoanProductPaymentScheduleModelingPageModelFactory } from '../model';

import { InterestRetesRowDataForm } from './InterestRetesRowDataForm';

const TrancheControlsHeader = modelView(
  retailLoanProductPaymentScheduleModelingPageModelFactory,
  ({ model }) => {
    const [isTranche, ignoreForCalculation, setIgnoreForCalculation, resetFormFields] =
      useUnit([
        model.$isTranche,
        model.$ignoreForCalculation,
        model.setIgnoreForCalculation,
        model.resetFormFields,
      ]);

    const handleIgnoreChange = (e: ChangeEvent<HTMLInputElement>) => {
      setIgnoreForCalculation(e.target.checked);
    };

    return (
      <GridRow>
        <Text font='Subtitle/Subtitle 2'>Параметры КД</Text>
        {isTranche && (
          <>
            <CheckboxField
              name='ignoreForCalculation'
              checked={ignoreForCalculation}
              dimension='s'
              required={false}
              onChange={handleIgnoreChange}
            >
              Не учитывать
            </CheckboxField>
            <div />
            <Button
              dimension='s'
              appearance='secondary'
              onClick={resetFormFields}
            >
              Сбросить значения
            </Button>
          </>
        )}
      </GridRow>
    );
  },
);

const LoanMainParamsFields = modelView(
  retailLoanProductPaymentScheduleModelingPageModelFactory,
  ({ model }) => {
    const { fields } = useForm(model.operationForm);
    const [isTranche, isDisabled] = useUnit([
      model.$isTranche,
      model.$ignoreForCalculation,
    ]);

    return (
      <>
        <GridRow>
          <SelectField
            data={fields.type}
            disabled={isTranche}
            label='Вид кредита'
            options={retailLoanProductTypeOptions}
          />
          <DateField
            disabled={isDisabled}
            data={fields.issueTime}
            label='Дата выдачи'
          />
          <DateField
            disabled={isDisabled}
            data={fields.expirationTime}
            label='Дата окончания'
          />
          <DateField
            disabled={isDisabled}
            data={fields.firstPayDate}
            label='Дата первого взноса'
            required={false}
          />
        </GridRow>
        <GridRow>
          <NumberField
            disabled={isDisabled}
            data={fields.amountValue}
            label='Сумма договора'
            precision={2}
          />
          <InputField
            disabled={isDisabled}
            data={fields.currency}
            label='Валюта договора'
            readOnly
          />
        </GridRow>
      </>
    );
  },
);

const InterestAccrualFields = modelView(
  retailLoanProductPaymentScheduleModelingPageModelFactory,
  ({ model }) => {
    const { fields } = useForm(model.operationForm);
    const isDisabled = useUnit(model.$ignoreForCalculation);

    return (
      <>
        <Text font='Subtitle/Subtitle 2'>Правила начисления процентов</Text>
        <GridRow columnCount={4}>
          <NumberField
            disabled={isDisabled}
            data={fields.accrualDay}
            label='День начисления'
          />
          <SelectField
            disabled={isDisabled}
            data={fields.accrualDateShift}
            label='Сдвиг даты начисления'
            options={retailLoanProductDateShiftOptions}
          />
        </GridRow>
      </>
    );
  },
);

const RepaymentRulesFields = modelView(
  retailLoanProductPaymentScheduleModelingPageModelFactory,
  ({ model }) => {
    const { fields } = useForm(model.operationForm);
    const isDisabled = useUnit(model.$ignoreForCalculation);

    return (
      <>
        <Text font='Subtitle/Subtitle 2'>Правила погашения</Text>
        <GridRow>
          <NumberField
            disabled={isDisabled}
            data={fields.dayPay}
            label='День платежа'
          />
          <SelectField
            disabled={isDisabled}
            data={fields.repaymentType}
            label='Тип погашения'
            options={retailLoanProductRepaymentTypeOptions}
          />
          <SelectField
            disabled={isDisabled}
            data={fields.repaymentPeriodicity}
            label='Тип планирования'
            options={retailLoanProductRepaymentPeriodicityOptions}
          />
          <SelectField
            disabled={isDisabled}
            data={fields.repaymentDateShift}
            label='Сдвиг даты погашения'
            options={retailLoanProductDateShiftOptions}
          />
        </GridRow>
        <GridRow>
          <NumberField
            disabled={isDisabled}
            data={fields.countPeriodDelay}
            label='Количество периодов отсрочки основного долга'
          />
        </GridRow>
      </>
    );
  },
);

export const OperationForm = modelView(
  retailLoanProductPaymentScheduleModelingPageModelFactory,
  ({ model }) => (
    <Column gap={5}>
      <TrancheControlsHeader model={model} />
      <LoanMainParamsFields model={model} />
      <InterestAccrualFields model={model} />
      <RepaymentRulesFields model={model} />
      <DataTable.View
        model={model.interestRatesModel.tableModel}
        title='Процентные ставки'
        RowDataForm={<InterestRetesRowDataForm model={model} />}
      />
    </Column>
  ),
);

//

import React from 'react';
import { useUnit } from 'effector-react';
import { FillWidthSpacer, modelView, Row, Text } from '@vtb-rtll-acrp/shared';
import { UiUnit } from '~/shared/lib/types';

import { withRbac } from '~/entities/user';

import { Operation } from '~/features/operation';
import {
  PaymentScheduleTypeSwitcher,
  RetailLoanProductPaymentSchedule,
} from '~/features/retail-loan-product';

import { retailLoanProductPaymentScheduleModelingPageModelFactory } from '../model';

import { OperationForm } from './OperationForm';
import * as S from './styled';

const TranchesTabMenu = modelView(
  retailLoanProductPaymentScheduleModelingPageModelFactory,
  ({ model }) => {
    const [
      trancheTabs,
      isParentLoanProduct,
      activeTrancheTabItemId,
      setActiveTrancheTabItemId,
    ] = useUnit([
      model.$trancheTabs,
      model.$isParentLoanProduct,
      model.$activeTrancheTabItemId,
      model.setActiveTrancheTabItemId,
    ]);

    if (!isParentLoanProduct) {
      return null;
    }

    return (
      <S.TranchesTabMenuWrapper>
        <S.TranchesTabMenu
          data-testid='retail-loan-product:operation:payment-schedule-modeling:tranches-tab-menu'
          dimension='m'
          activeTab={activeTrancheTabItemId}
          onChange={setActiveTrancheTabItemId}
          tabs={trancheTabs}
        />
      </S.TranchesTabMenuWrapper>
    );
  },
);

const PaymentScheduleSection = modelView(
  retailLoanProductPaymentScheduleModelingPageModelFactory,
  ({ model }) => {
    const isSimpleLoan = useUnit(model.$isSimpleLoan);

    return (
      <>
        <Row>
          <Text font='Subtitle/Subtitle 2'>Сформированный график платежей</Text>
          <FillWidthSpacer />
          <Row gap={4}>
            {isSimpleLoan && (
              <PaymentScheduleTypeSwitcher model={model.paymentScheduleModel} />
            )}
          </Row>
        </Row>
        <RetailLoanProductPaymentSchedule.View
          shouldLimitHeight
          model={model.paymentScheduleModel}
        />
      </>
    );
  },
);

export const RetailLoanProductPaymentScheduleModelingPage = withRbac(
  modelView(
    retailLoanProductPaymentScheduleModelingPageModelFactory,
    ({ model }) => {
      const isSimpleLoan = useUnit(model.$isSimpleLoan);

      return (
        <Operation.View
          model={model.operationModel}
          title='Моделирование графика платежей'
          customExecuteButtonTitle='Сформировать'
          fullHeightContent
        >
          <S.Content>
            <TranchesTabMenu model={model} />
            {isSimpleLoan && <OperationForm model={model} />}
            <PaymentScheduleSection model={model} />
          </S.Content>
        </Operation.View>
      );
    },
  ),
  UiUnit.RETAIL_LOAN_PRODUCT_PAYMENT_SCHEDULE_MODELING_OPERATION,
);

//


const collectValues = (option: OperationStep): string[] => {
  const values: string[] = [option.value];

  if (option.childrens && option.childrens.length > 0) {
    option.childrens.forEach((item) => {
      values.push(...collectValues(item));
    });
  }

  return values;
};

sample({
  clock: [openOperation, selectAllOptions],
  fn: () => operationSteps.flatMap(collectValues),
  target: $optionsList,
});

//

кажется, этот sample тоже стоит порефакторить — сейчас в fn 75 строк и внутри объявлены три рекурсивные функции. Плюс есть потенциальный баг: если вложенность будет > 2 уровней, collectAllParentOptions пойдет сверху вниз и корень не обновится (нужно идти снизу вверх через .reverse()).
предлагаю вынести хелперы наружу (в lib.ts) и переиспользовать ту же collectValues из прошлого коммента:
ts
// lib.ts
export const collectValues = (option: OperationStep): string[] => {
  const values: string[] = [option.value];

  if (option.childrens && option.childrens.length > 0) {
    option.childrens.forEach((item) => {
      values.push(...collectValues(item));
    });
  }

  return values;
};

export const collectAllParentOptions = (options: OperationStep[]): OperationStep[] =>
  options.flatMap((option) =>
    option.childrens?.length
      ? [option, ...collectAllParentOptions(option.childrens)]
      : []
  );

export const findRootOfSubtree = (
  options: OperationStep[],
  targetValue: string
): OperationStep | null => {
  for (const option of options) {
    if (option.value === targetValue) return option;
    if (option.childrens) {
      const found = findRootOfSubtree(option.childrens, targetValue);
      if (found) return found;
    }
  }
  return null;
};
Используйте код с осторожностью.
ну и сам sample тогда сильно похудеет и через Set будет читаться проще:
ts
sample({
  clock: setOptionsList,
  source: $optionsList,
  fn: (optionsList, clickedValue) => {
    const currentOption = findRootOfSubtree(operationSteps, clickedValue);
    const entireSubtree = currentOption ? collectValues(currentOption) : [];
    const hasAnyInList = optionsList.some((val) => entireSubtree.includes(val));

    const selectedSet = new Set(
      hasAnyInList
        ? optionsList.filter((val) => !entireSubtree.includes(val))
        : [...optionsList, ...entireSubtree]
    );

    collectAllParentOptions(operationSteps)
      .reverse()
      .forEach((parent) => {
        const descendants = collectValues(parent).filter((val) => val !== parent.value);
        const allChildrenSelected = descendants.every((val) => selectedSet.has(val));

        if (allChildrenSelected) {
          selectedSet.add(parent.value);
        } else {
          selectedSet.delete(parent.value);
        }
      });

    return [...selectedSet];
  },
  target: $optionsList,
});
