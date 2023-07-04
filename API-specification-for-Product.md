**API for FRONT-END**

1. Получить список всех продуктов постранично с пагинацией, отсортированных по переданному атрибуту:

    HTTP Method: GET

    URL: /api/products

    _Query Parameters:_

| Parameter          | Type      | Required | Description                    | Valid parameters   | Default  |
|--------------------|-----------|----------|--------------------------------|--------------------|----------|
| page              | integer    | false    | number of the page             | any integer >= 0   | 0        |
| size              | integer    | false    | amount of products on the page | any integer > 0    | 50       |
| sort_attribute    | string     | false    | sorting attribute              | price, quantity    | price    |
| sort_direction    | string     | false    | sorting direction              | asc, desc          | desc     |
          

    Query example:  /api/products?page=0&size=10&sort_attribute=price&sort_direction=desc


    Return products (json):

    {
      "content": [
        {
          "id": "3dc8d76a-d892-4875-8e97-ca4240929c4a",
          "name": "Arabica",
          "description": "A type of coffee that has a noble and mild taste with piquant sourness and exquisite aroma.
                          caffeine content does not exceed 1.5%.",
          "price": {
            "amount": 3.00,
            "currency": "USD"
          },
          "quantity": 10
        },
        {
          "id": "5f561767-c8d9-4cf2-ab10-e1b04c71ce52",
          "name": "Robusta",
          "description": "A kind of coffee for true connoisseurs of strength - grains contain a lot of caffeine. 
                          Robusta has a simpler, bitter and strong taste.",
          "price": {
            "amount": 2.00,
            "currency": "USD"
          },
          "quantity": 20
        }
      ],
      "page": 0,
      "size": 2,
      "totalElements": 30,
      "totalPages": 15
    }

    name                название продукта
    description         описание продукта
    price               цена продукта
        amount          цена
        currency        валюта
    quantity            количество единиц продукта
    page                номер страницы запрошенный клиентом
    size                количество продуктов на одной странице запрошенный клиентом
    totalElements       общее число типов продуктов в базе (для удобства пагинации)
    totalPages          количество страниц в базе (при текущем size)



API for Java client


