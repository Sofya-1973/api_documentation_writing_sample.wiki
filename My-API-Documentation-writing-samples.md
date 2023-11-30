Welcome to the api_documentation_writing_sample wiki! This is my technical writing portfolio.

# Sample Stripe API Documentation
## Introduction
-> what is Stripe; What's this API all about; is it REST API;Use this API for... finance management of online stores...
## How to Connect to the Stripe API
-> explain
...To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access...

## How to Authenticate to the Stripe API
go there... do that... obtain the API key
Stripe API supports the following types of authentication:
-bearer token
give an example how it may look like:....

## Requests and Responses of the stripe API
what are the requests you can use...
what are the responses...

## Functionality
what you can do with this particular API

As a developer using the stripe API you can:
- check balance on a credit card (enough for portfolio)
....

### Balance
You can use the balance request to find out what's the amount available on a credit card.

(данные из постмана)

`GET `operation is possible for this request.
End-point for this operation

`{{baseUrl}}/v1/balance`

Response will return standard codes:

Response Code 200 OK
Response Code 400 Bad request - when incorrect syntax is used
(в Postman в неправильном респонсе будет ссылка на описание ошибок "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown", нужно ее использовать для документации)

{ "object": "balance", "available": [ { "amount": 0, "currency": "usd", "source_types": { "card": 0 } } ], "livemode": false, "pending": [ { "amount": 0, "currency": "usd", "source_types": { "card": 0 } } ] }

#### Parameters
parameter1 - this is when you should use it; type: optional/mandatory; do we have prefixed values; enter the example...

