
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
