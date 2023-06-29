# API Specification for Payment Controller of Online-Store

## POST .../api/v1/payment

**Summary:**  
Returns Stripe session id for checkout.

**Description:**  
This API receives a JSON object containing a successful payment url, a cancelUrl, an order id.
It returns Stripe session id as a String for futher checkout procedure.

### Request:

| Parameter | In | Type  | Required | Description |
|-----------|----|-------|----------|-------------|
| successlUrl | body | string | true | URL to redirect a customer to if payment succeeds. |
| cancelUrl| body | string | true | URL to redirect a customer to if payment fails. |
| orderUUID | body | String| true | ID of the order the customer is paying for. |

**Request Example:**

POST .../api/v1/payment
```json
{
    "successlUrl": "URL",
    "cancelUrl": "URL",
    "orderID": 1
}
```
### Responses:

**200 OK**

| Parameter | Type  | Required | Description |
|-----------|-------|----------|-------------|
| sessionID | string | true | Stripe session id as a String for futher checkout procedure. |

**Response Example:**

```json
{
    "sessionID ": "HKFShhoww0523ithgjd"
}
```

**400 Bad Request**

If the client sends an invalid request, a 400 Bad Request should be returned.

| Parameter | Type  | Required | Description |
|-----------|-------|----------|-------------|
| error | string | true | Error message indicating the reason for the failure. |

**Response Examples:**

```json
{
    "error": "Order does not exist"
}
```