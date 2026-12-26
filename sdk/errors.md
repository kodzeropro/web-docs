# Обработка ошибок

Kodzero SDK предоставляет специальные классы ошибок для удобной обработки различных исключительных ситуаций.

## Типы ошибок

### KodzeroApiError
Возникает при ошибках API-запросов (4xx, 5xx ответы от сервера):

```ts
class KodzeroApiError extends Error {
  name: 'KodzeroApiError'
  url: string           // URL запроса
  statusCode: number    // HTTP код ответа
  message: string       // Сообщение об ошибке
  details: string       // Дополнительные детали
  fieldErrors?: Record<string, string[]> // Ошибки валидации по полям (только при ошибке валидации)
}
```

### KodzeroOptionsError
Возникает, если параметры (инпут) для создания или инициализации модели заданы некорректно (например, отсутствует обязательное поле или неверный тип параметра).

```ts
class KodzeroOptionsError extends Error {
  name: 'KodzeroValidationError'
  message: string       // Сообщение об ошибке
  errors: string[]      // Массив ошибок валидации
}
```

## Обработка ошибок API

### Базовый пример

```js
try {
  const invoice = await Invoice.get('non_existent_id')
} catch (error) {
  if (error.name === 'KodzeroApiError') {
    console.error('API ошибка:', error.message)
    console.error('HTTP код:', error.statusCode)
    console.error('URL:', error.url)
  } else {
    console.error('Неизвестная ошибка:', error)
  }
}
```

### Ошибки валидации

Если данные при создании или обновлении записи не прошли валидацию на сервере, API возвращает статус `422`, а в `error.fieldErrors` содержатся ошибки по каждому полю. Ключ — путь к полю (для вложенных полей через точку, например `random.test`), значение — массив сообщений:

```js
try {
  await Car.create({ model: 'BMW', year: '2020' })
} catch (error) {
  if (error.name === 'KodzeroApiError' && error.fieldErrors) {
    for (const [field, messages] of Object.entries(error.fieldErrors)) {
      console.error(`${field}: ${messages.join('; ')}`)
    }
    // model: Value must have at least 15 characters; Value must be between 15 and 16 characters
    // year: Check the type of 'year': expected Number, received String
  }
}
```

Подробнее о формате ответа: [Ошибки валидации API](/api/errors#ошибки-валидации).

### Обработка по HTTP-кодам

```js
try {
  await kodzero.auth.login({ email, password })
} catch (error) {
  if (error.name === 'KodzeroApiError') {
    switch (error.statusCode) {
      case 400:
        // Неверный запрос
        alert('Проверьте введённые данные')
        break
      case 401:
        // Не авторизован
        alert('Неверный email или пароль')
        break
      case 403:
        // Доступ запрещён
        alert('Доступ запрещён')
        break
      case 404:
        // Не найдено
        alert('Документ не найден')
        break
      case 422:
        // Ошибка валидации
        alert('Данные не прошли валидацию')
        console.error(error.fieldErrors)
        break
      case 429:
        // Слишком много запросов
        alert('Слишком много попыток. Подождите.')
        break
      case 500:
        // Ошибка сервера
        alert('Ошибка сервера. Попробуйте позже.')
        break
      default:
        alert(`Ошибка: ${error.message}`)
    }
  }
}
```
