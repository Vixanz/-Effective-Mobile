test2_api.md
# Задание 2. Проектирование REST API


## HTTP Method

GET

GET /api/v1/partner-stores

| Параметр | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| latitude | number | нет | Широта пользователя |
| longitude | number | нет | Долгота пользователя |
| cityId | integer | нет | Идентификатор города пользователя |

> Координаты пользователя должны быть required.

Authorization: Bearer <access_token>
Accept: application/json

GET /api/v1/partner-stores?latitude=55.7558&longitude=37.6176 HTTP/1.1
Host: api.green-parsley.ru
Authorization: Bearer eyJhbGc...
Accept: application/json


# Ответ

## HTTP status 200
{
  "stores": [
    {
      "id": 1,
      "name": "METRO",
      "logoUrl": "https://green-parsley.ru/logos/metro.png",
      "deliveryText": "Ближайшая доставка сегодня 21:00–22:00",
      "externalUrl": "https://online.metro.ru"
    },
    {
      "id": 2,
      "name": "Пятерочка",
      "logoUrl": "https://green-parsley.ru/logos/pyaterochka.png",
      "deliveryText": "Доствка от 30 до 60 минут",
      "externalUrl": "https://pyaterochka.ru"
    },
    {
      "id": 3,
      "name": "Магнит",
      "logoUrl": "https://green-parsley.ru/logos/magnit.png",
      "deliveryText": "Ближайшая доставка сегодня 11:00–13:05",
      "externalUrl": "https://magnit-group.ru"
    }
  ]
}


#Ошибки

## status 400 

{
    "code": "INVALID_REQUEST",
    "message": "Некорректные параметры запроса."
}

---

## status 401 

{
    "code": "UNAUTHORIZED",
    "message": "Требуется авторизация."
}


## Status 500

{
    "code": "INTERNAL_ERROR",
    "message": "Произошла ошибка на сервере пожалуйста подождите."
}

# Логика работы

1. Пользователь открывает экран выбора магазина.
2. Мобильное приложение отправляет GET-запрос /api/v1/partner-stores.
3. Backend получает список доступных партнерских магазинов.
4. Backend возвращает ответ JSON с названием магазина, логотипом, информацией о доставке и ссылкой на внешний сайт.
5. При нажатии на карточку магазина мобильное приложение открывает ссылку из поля externalUrl во внешнем браузере.
