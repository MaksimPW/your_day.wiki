## BASIS

Запросы к API отправляются/получаются в `json` формате. В них должен присутствовать Header `Content-Type: application/json`

Для полноценного доступа к серверу, пользователь должен авторизоваться. Подробнее: `POST /auth/sign_in`

Если пользователь не авторизован, ему приходит ответ: `{"errors": ["Authorized users only."]}`

***
### Sign in `POST /auth/sign_in`

Авторизация пользователя.

При успешной авторизации пользователь получает в ответе Headers, которые нужно будет вставлять в Headers следующих запросов.

**Пример Headers:**

```
"access-token": "wwwww",
"token-type":   "Bearer",
"client":       "xxxxx",
"expiry":       "yyyyy",
"uid":          "zzzzz"
```

 **Data Params**
  
| Param      | Type   | Required | Example    | Description
| :-------- | :----: | :------: | :-------- | :---------
| email      | string | true    | `user@example.com` | email
| password   | string | true    | `********` | password      

**Request `200`**
 **Body:** `{"email": "user@example.com", "password":"12345678"}`

**Response `200`**
**Body**:
```
{  "data":
 {
    "id": 3,
    "email": "user@example.com",
    "provider": "email",
    "uid": "user@example.com",
    "name": null,
    "nickname": null,
    "image": null
  }
}
```

> **Примечание:** Более подробную информацию по работе с токенами можно посмотреть в описании gem [devise_token_auth](https://github.com/lynndylanhurley/devise_token_auth)

***
### Sign up `POST /auth`

Регистрация пользователя с помощью email.

 **Data Params**
  
| Param      | Type   | Required | Example    | Description
| :-------- | :----: | :------: | :-------- | :---------
| email      | string | true    | `user@example.com` | email
| password   | string | true    | `********` | password      
| password_confirmation   | string | true    | `********` | password confirmation

**Request `200`**
 **Body:** `{"email": "user@example.com", "password": "12345678", "password_confirmation": "12345678"}`

**Response `200`**
```
{
  "status": "success",
  "data": {
    "id": 4,
    "email": "user@example.com",
    "provider": "email",
    "uid": "user@example.com",
    "created_at": "2017-03-04T12:22:39.625Z",
    "updated_at": "2017-03-04T12:22:39.787Z",
    "name": null,
    "nickname": null,
    "image": null
  }
}
```

**Response `422`**
```
{
  "status": "error",
  "data": {
    "id": null,
    "created_at": null,
    "updated_at": null,
    "provider": "email",
    "uid": "",
    "name": null,
    "nickname": null,
    "image": null,
    "email": "user@example.com"
  },
  "errors": {
    "password_confirmation": [
      "doesn't match Password"
    ],
    "password": [
      "is too short (minimum is 8 characters)"
    ],
    "email": [
      "has already been taken"
    ],
    "full_messages": [
      "Password confirmation doesn't match Password",
      "Password is too short (minimum is 8 characters)",
      "Email has already been taken"
    ]
  }
}
```

***
## RATING

Оценка пользователя. Каждый день Господин Пользователь может поставить оценку своего дня.

### Show Ratings `GET v1/ratings`

Показывает оценки пользователя за последние 30 дней.
Так же с помощью параметров `start_date` и `end_date` можно задать диапазон для вывода оценок пользователя.

 **Params**
  
| Param      | Type   | Required | Example    | Description
| :--------: | :----: | :------: | :--------: | :---------
| start_date | string | false    | `2017-02-28` | Начальная дата
| end_date   | string | false    | `2017-03-01` | Конечная дата      

**Response `200`**
  **Body:** `[{"id":1,"day":"2017-02-27","value":5}, {"id":2,"day":"2017-02-28","value":9}]`

***
### Show Rating `GET v1/ratings/:id`

Показывает оценку пользователя за один день по `id`.

 **Params**
  
| Param      | Type   | Required | Example    | Description
| :--------: | :----: | :------: | :--------: | :---------
| id         | number | true     | `1`          | id

**Response `200`**
  **Body:** `{"id":1,"day":"2017-02-27","value":5}`

**Response `404`**
  **Body:** `{"status":404,"error":"Not Found"}`

***
### Show Rating  `GET v1/ratings/:date`

Показывает оценку пользователя за один день по `date`.

**Params**

| Param      | Type   | Required | Example    | Description
| :--------: | :----: | :------: | :--------: | :---------
| date       | string | true     | `2017-02-28` | Дата

**Response `200`**
  **Body:** `{"id":1,"day":"2017-02-27","value":5}`

**Response `404`**
  **Body:** `{"status":404,"error":"Not Found"}`

***
### Create Rating `POST v1/ratings`

Создает оценку пользователя за выбранный день.
Внутри параметра `rating` нужно указать `value` и `day`.
`value` может иметь значение от 0 до 10.
Пользователь не может создать несколько оценок за один день, но он может обновить текущую с помощью метода `PATCH`.

**Data Params**

| Param      | Type   | Required | Example    | Description
| :--------: | :----: | :------: | :--------: | :---------
| rating     | array  | true     | `{"value":10, "day":"2017-03-01"}` | Данные оценки

**Request `200`**
 **Body:** `{"rating":{"day":"2017-03-01", "value":8}}`

**Response `200`**
 **Body:** `{"id":3,"day":"2017-03-01","value":8}`

**Request `422`**
 **Body:** `{"rating":{"day":"2017-03-02", "value":11}}`
 
**Response `422`**
 **Body:** `{"errors":{"value":["is not included in the list"]}}`

***
### Update Rating `PATCH v1/ratings/:id`

Обновляет оценку пользователя за выбранный день.
Так же можно в значения параметра `id` вписать дату в формате `yyyy-mm-dd`

**Params**

| Param      | Type   | Required | Example    | Description
| :--------: | :----: | :------: | :--------: | :---------:
| id         | number/string  | true    | `1`/`2017-02-01` | id / date

**Data Params**

| Param      | Type   | Required | Example    | Description
| :--------: | :----: | :------: | :--------: | :---------
| rating     | array  | true     | `{"value":10}` | Данные оценки

**Request `200`**
 **Body:** `{"id":9,"rating":{"value":9}}`

**Response `200`**
 **Body:** `{"id":9,"day":"2017-03-20","value":9}`
 
**Response `422`**
 **Body:** `{"errors":{"value":["is not included in the list"]}}`