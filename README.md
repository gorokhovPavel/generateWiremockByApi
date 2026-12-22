{
  "request": {
    "method": "GET",
    "urlPath": "/v1/guaranteedRate/detail",
    "queryParameters": {
      "number": {
        "equalTo": "V625/0000-0009999"
      }
    }
  },
  "response": {
    "status": 200,
    "headers": {
      "Content-Type": "application/json"
    },
    "bodyFileName": "guaranteedRateDetail.success.json"
  }
}

//

{
  "data": {
    "additionalServices": {
      "closeDate": "1970-01-01",
      "expirationDate": "1970-01-01",
      "id": "2550438c-c922-4670-8be1-70f5111709ab",
      "isContract": false,
      "isPackage": false,
      "openDate": "1970-01-01",
      "productInstanceId": "aec222a1-48ed-47ca-a81b-d01a4e91a745",
      "rates": [
        {
          "rate": {
            "denominator": 100,
            "numerator": 1690
          },
          "type": "TECHNICAL"
        }
      ],
      "revocationInfo": "Выход на просрочку 17.11.2024",
      "scheme": "RENEWABLE",
      "serviceParameters": {
        "commissionAmount": {
          "amount": "19500",
          "currency": "RUB"
        }
      },
      "status": "SUSPENDED",
      "type": "GUARANTEED_RATE"
    },
    "closeDate": "1970-01-01",
    "guaranteedRateAmount": 123.45,
    "migrationDate": "1970-01-01",
    "openDate": "1970-01-01"
  },
  "status": {
    "bcode": "string",
    "eid": "string",
    "generator": "string",
    "message": "string"
  }
}
