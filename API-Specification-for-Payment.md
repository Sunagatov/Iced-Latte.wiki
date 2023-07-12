# Specification for Payment API of Online-Store

## POST .../api/v1/payment/process

**Summary:**  
Returns basic information about the transaction.

**Description:**  
Processes the payment transaction securely using Stripe API. The transaction information will be sent using SSL encryption.

### Request:

| Parameter | In | Type    | Required | Description                                            |
|-----------|----|---------|----------|--------------------------------------------------------|
| sessionId | body | string  | true | This id obtained from the Stripe Initiate Checkout API |х

**Request Example:**

POST .../api/v1/payment/process
```json
{
    "sessionID ": "cs_test_a13SoT8RX0lOKwOB4szxzElPMsgvDGX1fEAW28ZDhoVoEkpfpr8xfltsHi"
}
```
### Responses:

**200 OK**

| Parameter | Type   | Required | Description                                   |
|-----------|--------|----------|-----------------------------------------------|
| id        | long   | true | Customer payment id.                          |
| status    | string | true | Customer payment status code.             |
| message   | string | true | Brief description about customer payment. |
| currency  | string | true | Сurrency value for payment.                   |

**Response Example:**

```json
{
    "id": 1,
    "status ": "Successful",
    "message ": "Brief description about customer payment",
    "currency": "usd"
}
```

**400 Bad Request**

If the client sends an invalid request, a 400 Bad Request should be returned.

| Parameter | Type      | Required | Description                                         |
|-----------|-----------|----------|-----------------------------------------------------|
| message | string    | true | Error message indicating the reason for the failure. |
| timestamp | timestamp | true | Indicating the failure time.                        |
| code | integer   | true | Error code.    |

**Response Examples:**

```json
{
    "message": "Сard with this number does not exist",
    "timestamp": "2023-06-04 18:24:54",
    "code": 12
}
```
```json
{
    "message": "Invalid card expiration date",
    "timestamp": "2023-06-04 18:24:54",
    "code": 13
}
```
```json
{
    "error": "Invalid card CVC number",
    "timestamp": "2023-06-04 18:24:54",
    "code": 14
}
```


## GET .../api/v1/payment/status/{transactionId}

**Summary:**  
Returns transaction Status and Details.

**Description:**  
Retrieves the status and details of a particular payment transaction. If the payment was successful, the response will include relevant transaction details. 
If there was an error in the payment processing or currency conversion, detailed information on what went wrong will be provided.

### Request:

| Parameter | In   | Type  | Required | Description          |
|-----------|------|-------|----------|----------------------|
| id        | url  | string | true | Customer payment id. |

**Request Example:**

POST .../api/v1/payment/status/fc2d5a1c-1aa5-11ee-be56-0242ac120002

### Responses:

**200 OK**

| Parameter | Type    | Required | Description                               |
|-----------|---------|----------|-------------------------------------------|
| id        | long    | true | Customer payment id                       |
| amount    | decimal | true | Customer payment amount information.      |
| currency  | string  | true | Customer payment string information.      |
| status    | string  | true | Customer payment status information.      |
| message   | string  | true | Customer payment description information. |
| products  | array   | true | Customer payment products information.    |

**Response Example:**

```json
{
  "transactionDetails  ": {
    "id": 1,
    "amount": 30.00,
    "currency": "usd",
    "status" : "Successful",
    "message": "Transaction processed successfully",
    "products": [
      {
        "id": "3dc8d76a-d892-4875-8e97-ca4240929c4a",
        "name": "Arabica",
        "description": "A type of coffee that has a noble and mild taste with piquant sourness and exquisite aroma. Caffeine content does not exceed 1.5%.",
        "amount": 3.00,
        "currency": "usd",
        "quantity": 10
      },
      {
        "id": "5f561767-c8d9-4cf2-ab10-e1b04c71ce52",
        "name": "Robusta",
        "description": "A kind of coffee for true connoisseurs of strength - grains contain a lot of caffeine. Robusta has a simpler, bitter and strong taste.",
        "amount": 2.00,
        "currency": "usd",
        "quantity": 15
      }
    ]
  }
}
```

**400 Bad Request**

If the client sends an invalid request, a 400 Bad Request should be returned.

| Parameter | Type      | Required | Description                                         |
|-----------|-----------|----------|-----------------------------------------------------|
| message | string    | true | Error message indicating the reason for the failure. |
| timestamp | timestamp | true | Indicating the failure time.                        |
| code | integer   | true | Error code.    |

**Response Examples:**

```json
{
    "message": "Transaction with given id was not found",
    "timestamp": "2023-06-04 18:24:54",
    "code": 22
}
```

```json
{
    "message": "Failed to process the transaction because the user has insufficient funds on the account",
    "timestamp": "2023-06-04 18:24:54",
    "code": 23
}
```

## API for Java client

```java
interface PaymentApi {

    /**
     * Метод предназначен для обработки платежа, на основании предоставленных пользовательских данных,
     * таких как: оплаченные продукты, сумма платежа, валюта и т.д
     *
     * @param request запрос на инициирование процесса обработки платежа
     * @return объект содержащий в себе индентификатор, статус, описание платежа
     */
     
     ResponseEntity<PaymentResponse> paymentProcess(PaymentRequest paymentRequest);

    /**
     * Метод для получения полной информации о пользовательском платеже по ее идентификатору.
     *
     * @param id идентификатор пользовательского платежа
     * @return объект содержащий в себе полную информацию о пользовательском платеже
     */

    ResponseEntity<PaymentDetailsResponse> getPaymentDetails(Long id);

}


    /**
     * @id идентификатор пользовательского платежа
     * @amount общая сумма платежа
     * @message описание платежа
     * @currency валюта пользовательского платежа
     * @status статус пользовательского платежа
     * @products продукты ассоциированые с платежом
     */
     
     public record PaymentDetailsResponse(Long id,
                                     Long amount,
                                     String currency,
                                     PaymentStatus status,
                                     String message,
                                     List<Product> products) {}
         
     /**
     * @id идентификатор пользовательского платежа
     * @amount общая сумма платежа
     * @currency валюта пользовательского платежа
     * @status статус пользовательского платежа
     */
                                 
     public record PaymentResponse(Long id,
                            String message,
                            String currency,
                            PaymentStatus status) {}
     
    /**
     * @sessionId идентификатор checkout session, полученный при помощи Stripe API,
     *  нужен для передачи данных из checkout в backend side
     */      
                          
    public record PaymentRequest(String sessionId) {}
```