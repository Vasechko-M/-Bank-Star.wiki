# REST API документация

## Единственный эндпоинт
`GET /recommendation/{user_id}`

## Пример запроса

`curl -X GET "http://localhost:8080/recommendation/cd515076-5d8a-44be-930e-8d4fcb79f42d"`

## Пример ответа
`{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "name": "Invest 500",
      "text": "Откройте свой путь к успеху..."
    }
  ]
}`

## Ответ без рекомендаций
`{
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "recommendations": []
}`

## Тестовые пользователи
147f6a0f-3b91-413b-ab99-87f081d60d5a → Invest 500

59efc529-2fff-41af-baff-90ccd7402925 → Top Saving

ab138afb-f3ba-4a93-b74f-0fcee86d447f → Простой кредит

