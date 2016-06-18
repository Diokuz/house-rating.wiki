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
        rating: 8.9
    },
    auto: {
        details: {
            driveToCenterTime: 15, // минуты
            driveToCenterInTraffic: 45, // минуты, в час пик
        },
        rating: 8.9
    },
    transport: {
        details: {
            nearestMetroStation: { name: "Курская", location: 12.345,45.678, walkTime: 5 },
            nearestBusStop: { @todo },
            timeToCenter: 25, // минуты до центра на общ.транспорте
        },
        rating: 8.9
    },
    education: {
        details: {
            // @todo
        },
        rating: 8.9
    },
    apartments: {
        details: {
            averageRent: 30000, // RUR
            averageCost: 10000000
        },
        rating: 8.9
    },
    ecology: {
        details: {
            // @todo
        },
        rating: 8.9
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