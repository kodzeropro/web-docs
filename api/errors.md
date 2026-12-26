# Коды ошибок

При возникновении ошибки API возвращает JSON с описанием проблемы.

## Формат ошибки

```json
{
  "ok": false,
  "error": "<string>"
}
```

## Ошибки валидации

Если данные при создании или обновлении записи не прошли валидацию, API возвращает HTTP статус `422`, а ответ дополнительно содержит поле `fieldErrors` — объект, где ключ — путь к полю, а значение — массив сообщений об ошибках для этого поля:

```json
{
  "ok": false,
  "error": "Validation failed",
  "fieldErrors": {
    "title": [
      "Value must have at least 5 characters",
      "Value must be between 5 and 100 characters"
    ],
    "version": [
      "Check the type of 'version': expected Number, received String"
    ]
  }
}
```

- Для вложенных полей путь указывается через точку (например, `key.level2`).
- Одно поле может содержать несколько ошибок.
- Поле `fieldErrors` присутствует только в ошибках валидации.

## Коды ошибок

### 400 Bad Request

| Код | Описание |
|-----|----------|
| `INVALID_REQUEST` | Неверный формат запроса |

### 401 Unauthorized

| Код | Описание |
|-----|----------|
| `UNAUTHORIZED` | Требуется авторизация |
| `INVALID_TOKEN` | Недействительный токен |
| `TOKEN_EXPIRED` | Токен истёк |

### 403 Forbidden

| Код | Описание |
|-----|----------|
| `FORBIDDEN` | Нет доступа к ресурсу |
| `METHOD_DISABLED` | Метод отключён в настройках |

### 404 Not Found

| Код | Описание |
|-----|----------|
| `NOT_FOUND` | Запись не найдена |
| `COLLECTION_NOT_FOUND` | Коллекция не найдена |

### 422 Unprocessable Entity

| Код | Описание |
|-----|----------|
| `VALIDATION_ERROR` | Данные не прошли валидацию (см. [Ошибки валидации](#ошибки-валидации)) |

### 429 Too Many Requests

| Код | Описание |
|-----|----------|
| `RATE_LIMIT` | Превышен лимит запросов |

### 500 Internal Server Error

| Код | Описание |
|-----|----------|
| `INTERNAL_ERROR` | Внутренняя ошибка сервера |

## Обработка ошибок

Рекомендуется проверять поле `ok` в каждом ответе:

```javascript
const response = await fetch(url)
const data = await response.json()

if (!data.ok) {
  console.error(`Error: ${data.error}`)

  if (data.fieldErrors) {
    for (const [field, messages] of Object.entries(data.fieldErrors)) {
      console.error(`${field}: ${messages.join('; ')}`)
    }
  }
  return
}

// Работа с data.result
```
