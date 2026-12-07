# BirthdayTracker API Documentation

API приложения «Трекер дней рождения». Документация описывает запросы Postman-коллекции, которая работает с Mock Server (реального бэкенда нет).

## Mock Server URL

`https://8699d7bd-e35a-4506-8ac2-50298d1fbd8d.mock.pstmn.io`



## Endpoints

### Authentication

* `POST /auth/login` — авторизация пользователя

### Contacts

* `GET /contacts` — получить все контакты (с днями до дня рождения)
* `POST /contacts` — создать контакт
* `PATCH /contacts/:id` — обновить контакт
* `DELETE /contacts/:id` — удалить контакт
* `GET /contacts/:id/gifts` — идеи подарков контакта

### Categories

* `GET /categories` — получить категории

## Files

* `postman/BirthdayTracker\_API\_Collection.json` — коллекция (Collection v2.1)
* `postman/BirthdayTracker\_Local\_Environment.json` — окружение с переменными
* `docs/api/` — копии экспортированных файлов

## Variables

|Variable|Назначение|
|-|-|
|`base\_url`|URL Mock Server|
|`auth\_token`|токен, сохраняется тестом запроса Login|
|`user\_id`|ID пользователя, сохраняется после Login|
|`contact\_id`|ID первого контакта, сохраняется после Get All Contacts|
|`created\_contact\_id`|ID созданного контакта|

## Examples

### Login

`POST {{base\_url}}/auth/login?username=npetin`

Тело запроса:

```json
{
  "username": "npetin",
  "password": "testpass123"
}
```

**Success - Login**

* URL: `{{base\_url}}/auth/login?username=npetin`
* Status: 200 OK

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.mock\_token",
  "user\_id": 1,
  "username": "npetin",
  "message": "Login successful"
}
```

**Error - Invalid credentials**

* URL: `{{base\_url}}/auth/login?username=npetin1`
* Status: 401 Unauthorized

```json
{
  "error": "Invalid credentials",
  "code": "AUTH\_ERROR"
}
```

Тесты: Status code is 200, Response is JSON, Response has auth token, Save auth data

### Get All Contacts

`GET {{base\_url}}/contacts?sort=birthday`

**Success - With contacts**

* URL: `{{base\_url}}/contacts?sort=birthday`
* Status: 200 OK

```json
{
  "contacts": \[
    {
      "id": 2,
      "name": "Игорь Петров",
      "birth\_date": "1985-12-20",
      "category\_id": 2,
      "age": 40,
      "days\_until\_birthday": 13,
      "created\_at": "2026-10-29T14:30:00Z"
    },
    {
      "id": 1,
      "name": "Анна Смирнова",
      "birth\_date": "1999-03-12",
      "category\_id": 1,
      "age": 27,
      "days\_until\_birthday": 95,
      "created\_at": "2026-10-28T10:00:00Z"
    }
  ]
}
```

**Success - Empty list**

* URL: `{{base\_url}}/contacts?category\_id=99`
* Status: 200 OK

```json
{
  "contacts": \[]
}
```

Тесты: Status code is 200, Response has contacts array, Contact has correct structure, Response time is acceptable, Save first contact ID

### Create Contact

`POST {{base\_url}}/contacts?name=Maria`

Тело запроса:

```json
{
  "name": "Мария Иванова",
  "birth\_date": "2000-07-25",
  "category\_id": 1
}
```

**Success - Contact created**

* URL: `{{base\_url}}/contacts?name=Maria`
* Status: 201 Created

```json
{
  "contact\_id": 3,
  "message": "Contact created successfully",
  "created\_at": "2026-12-07T09:00:00Z"
}
```

**Error - Validation failed**

* URL: `{{base\_url}}/contacts?name=`
* Status: 400 Bad Request

```json
{
  "error": "Validation failed",
  "code": "VALIDATION\_ERROR",
  "details": {
    "name": "Name is required"
  }
}
```

**Error - Duplicate contact**

* URL: `{{base\_url}}/contacts?name=Ivan`
* Status: 409 Conflict

```json
{
  "error": "Contact already exists",
  "code": "CONFLICT\_ERROR",
  "details": {
    "name": "Contact with this name and birth date already exists"
  }
}
```

Тесты: Status code is 201, Contact creation response structure

### Update Contact

`PATCH {{base\_url}}/contacts/1`

Тело запроса:

```json
{
  "birth\_date": "2000-07-26",
  "category\_id": 2
}
```

**Success - Contact updated**

* URL: `{{base\_url}}/contacts/1`
* Status: 200 OK

```json
{
  "message": "Contact updated"
}
```

**Error - Contact not found**

* URL: `{{base\_url}}/contacts/999`
* Status: 404 Not Found

```json
{
  "error": "Contact not found",
  "code": "NOT\_FOUND"
}
```

Тесты: Status code is 200, Response confirms update

### Delete Contact

`DELETE {{base\_url}}/contacts/1`

**Success - Contact deleted**

* URL: `{{base\_url}}/contacts/1`
* Status: 200 OK

```json
{
  "message": "Contact deleted"
}
```

**Error - Contact not found**

* URL: `{{base\_url}}/contacts/999`
* Status: 404 Not Found

```json
{
  "error": "Contact not found",
  "code": "NOT\_FOUND"
}
```

Тесты: Status code is 200, Response confirms deletion

### Get Gift Ideas

`GET {{base\_url}}/contacts/2/gifts`

**Success - With gift ideas**

* URL: `{{base\_url}}/contacts/2/gifts`
* Status: 200 OK

```json
{
  "gifts": \[
    {
      "id": 1,
      "title": "Книга по фотографии",
      "status": "Идея"
    },
    {
      "id": 2,
      "title": "Рюкзак",
      "status": "Куплено"
    }
  ]
}
```

Тесты: Status code is 200, Response has gifts array

### Get Categories

`GET {{base\_url}}/categories?archived=false`

**Success - archived false**

* URL: `{{base\_url}}/categories?archived=false`
* Status: 200 OK

```json
{
  "categories": \[
    {
      "id": 1,
      "name": "Друзья",
      "archived": false
    },
    {
      "id": 2,
      "name": "Семья",
      "archived": false
    },
    {
      "id": 3,
      "name": "Коллеги",
      "archived": false
    }
  ]
}
```

**Success - archived true**

* URL: `{{base\_url}}/categories?archived=true`
* Status: 200 OK

```json
{
  "categories": \[
    {
      "id": 4,
      "name": "Одноклассники",
      "archived": true
    }
  ]
}
```

Тесты: Status code is 200, Response has categories array, Category has id and name

## Status codes

|Код|Значение|Где используется|
|-|-|-|
|200|OK|успешные GET, PATCH, DELETE, Login|
|201|Created|создание контакта|
|400|Bad Request|ошибка валидации (нет имени)|
|401|Unauthorized|неверные учётные данные|
|404|Not Found|контакт не найден|
|409|Conflict|контакт уже существует|



