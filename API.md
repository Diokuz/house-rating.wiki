## Запрос рейтинга

```
GET /rating?lon=123&lat=456
```

#### Параметры

```
lon – долгота, число
lat – широта, число
```

#### Ответ

```js
// json
{
    total: 65,
    infrastructure: {
        details: {
            shops: 77,
            banks: 49,
            // etc
        },
        total: 89
    },
    auto: {
        details: {
            // @todo
        },
        total: 34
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