# API

## RATING

### Show Ratings `GET v1/ratings`

Показывает оценки пользователя за последние 30 дней
Так же с помощью параметров `start_date` и `end_date` можно задать диапазон для вывода оценок пользователя.

 **URL Params**
  
| Param      | Type   | Required | Example    | Description
| :--------: | :----: | :------: | :--------: | :---------
| start_date | string | false    | 2017-02-28 | Начальная дата
| end_date   | string | false    | 2017-03-01 | Конечная дата      

**Response `200`**
  **Body:** `[{"id":1,"day":"2017-02-27","value":5}, {"id":2,"day":"2017-02-28","value":9}]`

### Show Rating `GET v1/ratings/:id`

Показывает оценку пользователя за один день по `id`

 **URL Params**
  
| Param      | Type   | Required | Example    | Description
| :--------: | :----: | :------: | :--------: | :---------
| id         | number | true     | 1          | id

**Response `200`**
  **Body:** `{"id":1,"day":"2017-02-27","value":5}`

**Response `404`**
  **Body:**`{"status":404,"error":"Not Found"}`

### Show Rating by date `GET v1/TODO`

### Create Rating `POST v1/ratings`

### Update Rating `PATCH v1/ratings/:id`




