1. Получить список всех активных продуктов постранично с пагинацией, отсортированных по цене:

    HTTP Method: GET

    URL: /api/products

    Query Parameters:

        page - номер страницы (начиная с 0)

        size - количество продуктов на странице

        sort - поле и направление сортировки (price, desc)


`
{
  "content": [
    {
      "id": 1,
      "name": "Product 1",
      "description": "Description of product 1",
      "price": {
        "amount": 20.00,
        "currency": "USD"
      },
      "quantity": 10
    },
    {
      "id": 2,
      "name": "Product 2",
      "description": "Description of product 2",
      "price": {
        "amount": 10.00,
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
`