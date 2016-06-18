## Запрос рейтинга

```
GET /rating?id=123456789&location=12.3456789,89.01234
```

Обязательные параметры

```
location - два числа через запятую: широта (-90..+90), долгота (-180..+180)
id - идшник здания
```

Ответ

```js
// json
{
    total: 65,
    // Рейтинг пользователей
    user: {
        total: 12
    },
    // Инфраструктура
    infrastructure: {
        details: {
            shops: 77,
            banks: 49,
            // etc
        },
        total: 89
    },
    auto: {
        driveToCenterTime: 15, // минуты
        driveToCenterInTraffic: 45 // минуты, в час пик
    },
    transport: {
        details: {
            // @todo
        },
        total: 89
    },
    education: {
        details: {
            // @todo
        },
        total: 89
    },
    price: {
        details: {
            // @todo
        },
        total: 89
    },
    ecology: {
        details: {
            // @todo
        },
        total: 89
    },
    // etc
}
```

## Сабмит пользовательского рейтинга

```
POST /user
```

Параметры

```
rating – число от 0 до 100, пользовательский рейтинг
[comment] - комментарий к рейтингу
```