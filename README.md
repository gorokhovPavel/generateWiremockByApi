
{
  "mappings": [
    {
      "request": {
        "method": "GET",
        "urlPath": "/v1/retail-loan-product-instance/getListOfAgreements",
        "queryParameters": {
          "retailLoanProductInstanceId": {
            "equalTo": "30e415bb-a63d-4de7-b410-57d80654e0e0"
          }
        }
      },
      "response": {
        "status": 200,
        "bodyFileName": "agreements-id-1.json"
      }
    },
    {
      "request": {
        "method": "GET",
        "urlPath": "/v1/retail-loan-product-instance/getListOfAgreements",
        "queryParameters": {
          "retailLoanProductInstanceId": {
            "equalTo": "второй-твой-айдишник"
          }
        }
      },
      "response": {
        "status": 200,
        "bodyFileName": "agreements-id-2.json"
      }
    }
  ]
}

import { attach, createEffect, createStore, Effect, Store } from 'effector';
import {
  attachGetArrangementDetailFx,
  attachGetArrangementsListFx,
} from '~/entities/retail-loan-product';

interface Params {
  $userId: Store<string | null>;
  $clientId: Store<string | null>;
  $clientFullname: Store<string | null>;
  $productId: Store<string | null>;
  $productSystem: Store<string | null>;
}

export const attachGetFullArrangementDetailFx = ({
  $userId,
  $clientId,
  $clientFullname,
  $productId,
  $productSystem,
}: Params): Effect<void, NewArrangementDetailResponseDto | null> => {
  // 1. Создаем сторы один раз при инициализации
  const $date = createStore(getCurrentMoscowDateString());
  const $additionalAgreementType = createStore(ArrangementType.PLAN_CONDITION);
  const $additionalAgreementSystem = createStore(RisCode.PPCF);

  // 2. Аттачим эффекты на верхнем уровне
  const getArrangementsListFx = attachGetArrangementsListFx({
    $userId,
    $clientId,
    $productId,
    $date,
  });

  // 3. Вместо ручного createStore(id) можно использовать store с null 
  // и маппить параметры или передать стор, но т.к. базовый attachGetArrangementDetailFx 
  // жестко требует $additionalAgreementId: Store<string | null>, 
  // создаем стор и передаем значение через эффект:
  const $additionalAgreementId = createStore<string | null>(null);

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

  // Обертка, чтобы удобно передавать id без костылей с ({}) и обновлять стор
  const fetchDetailByIdFx = attach({
    source: $additionalAgreementId,
    effect: (_, id: string) => {
      // Если базовый эффект нельзя менять, а он читает из $additionalAgreementId,
      // в Effector 23+ лучше использовать sample, но в рамках одного эффекта:
      return getArrangementDetailFx(undefined as unknown as void);
    },
  });

