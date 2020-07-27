## Protocol:

HTTP REST

All endpoints are POST (unless otherwise specified) with both request and response of type “application/json”

Financial numbers are often formatted as a string as JSON does not have a decimal type

## API Authorization

Certain API endpoints require signing with the API secret.

Authorization is achieved with an HMAC SHA256 signature.

1. Use the ASCII bytes representation of the request body as the message
2. Compute the HMAC SHA256 of the message using the ASCII bytes representation of the api secret
   `signature = HmacSha256(api_secret, message)`
3. Convert the signature into a base64 string
   `signature = base64.b64encode(signature)`
4. Provide the signature as a header (`X-Signature`) in the request 

#### Endpoint: “rates”

Get the current exchange rates for this merchant

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY
   * “nonce” (int): The request nonce

Response fields:
   * “customer” (string): The rate to convert NZD->ZAP to show prices to a customer
   * “merchant” (string): The rate to convert ZAP->NZD for settlement
   * “settlement_address” (string): The address to send ZAP settlement transactions to

#### Endpoint: “banks”

Get the list of bank accounts configured for the current merchant

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY
   * “nonce” (int): The request nonce

Response fields:
   * “banks” (array): An array of bank objects
      * “token” (string): The bank token (identifier)
      * “account_number” (string):
      * “default_account” (boolean):

#### Endpoint: “settlement”

Create a ZAP settlement

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY
   * “nonce” (int): The request nonce
   * “bank“ (string): The bank token representing the bank account to settle to
   * “amount“ (int): The amount of ZAP to settle (in ZAP cents)

Response fields:
   * “token” (string): The settlement token (identifier)
   * “date” (int): The creation date of the settlement
   * “amount” (int): The amount to ZAP to settle (in ZAP cents)
   * “amount_receive” (int): The amount of NZD to receive on settlement (in cents)
   * “bank_account” (string): The bank account to settle to
   * “settlement_address” (string): The settlement address to send ZAP to
   * “txid” (string): The transaction ID of the ZAP settlement transaction
   * “status” (string): The status of the settlement

#### Endpoint: “settlement_set_txid”

Update a settlement once the transaction is sent

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY
   * “nonce” (int): The request nonce
   * “token“ (string): The settlement token
   * “txid“ (string): The settlement transaction ID

Response fields:
   * “token” (string): The settlement token (identifier)
   * “date” (int): The creation date of the settlement
   * “amount” (int): The amount to ZAP to settle (in ZAP cents)
   * “amount_receive” (int): The amount of NZD to receive on settlement (in cents)
   * “bank_account” (string): The bank account to settle to
   * “settlement_address” (string): The settlement address to send ZAP to
   * “txid” (string): The transaction ID of the ZAP settlement transaction
   * “status” (string): The status of the settlement
