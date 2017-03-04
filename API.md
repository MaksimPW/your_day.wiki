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