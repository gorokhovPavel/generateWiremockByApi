"conditions": [
  {
    "id": "1ccf2df3-67be-46f9-ae49-e0e2d89417f1",
    "name": "Страховой репрайс. Активация дисконта",
    "triggers": [
      {
        "id": "556e5a43-cdd0-4c83-b679-99a0434fa4d3",
        "name": "Переключение страхового дисконта",
        "status": "ACTIVE",
        "isContinueTracking": true
      },
      {
        "id": "1eddb3eb-3bf9-4b2f-9ec5-5142493e2003",
        "name": "Страхование жизни",
        "status": "ACTIVE",
        "isContinueTracking": true
      },
      {
        "id": "ff6e1acc-a3f0-4d03-bb1e-c6843f02b50e",
        "name": "Страхование недвижимости",
        "status": "SUSPENDED_UPON_REQUEST",
        "isContinueTracking": true
      }
    ],
    "status": "SUSPENDED_UPON_REQUEST",
    "periodicity": [
      {
        "id": "0f2811e3-588f-4e6c-b1ac-8dacccd07fbf",
        "value": "01.08.yyyy"
      }
    ]
  },
  {
    "id": "e5cef231-36d9-4304-90aa-5a15741edac7",
    "name": "Трудоустройство_test",
    "triggers": [
      {
        "id": "548ba75f-f8bb-4fbc-8b45-03a38b178b1d",
        "name": "Включение штрафной ставки",
        "status": "INACTIVE",
        "isContinueTracking": false
      }
    ],
    "status": "INACTIVE"
  }
],
