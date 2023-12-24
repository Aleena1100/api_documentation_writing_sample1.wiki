This is the technical writing portfolio of Aleena Sebastian.


#samples Stripe API Documentation
## Introduction 
 -> what is Stripe; what is API all about; Use this API for ... financial management of online stores
## How to connect to the Stripe API
... To connect to the Stripe API, you need to use the https://www.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access...
## How to Authenticate to the Stripe API
go there... do that... obtain the API Key.
Stripe AIPI supports the following types of authentication:
- bearer token...
give an example how it may look like:
Authorization bearer: 

## Request and Responses of the Strive API
what are the requests you can use...
what can you expect as response...

## Functionality  
what can one do using the API

As a developer using the Stripe API you can:
- you can check balance of credit card

## Balance
You can use the balance request to find out the amount available on a credit card.

GET operation is possible only for this request.
END point for this operation: 

`**{{baseUrl}}/v1/balance**`
**Responses:
Response will return standard codes.

Response Code '200: OK'
{
  "object": "balance",
  "available": [
    {
      "amount": 0,
      "currency": "inr",
      "source_types": {
        "card": 0
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 0,
      "currency": "inr",
      "source_types": {
        "card": 0
      }
    }
  ]
}


** Parameters:
<Parameter 1>: this is when you should use it; type: optional/mandatory 
