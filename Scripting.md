# Scripting — скрипты

Когда нужно не заменить ответ целиком, а поменять одно поле, добавить заголовок или сделать что‑то по условию. Скрипт пишется на JavaScript и срабатывает сам на каждый подходящий запрос.

![Scripting](images/script.png)

## Как создать

- Кнопка **Scripting** на панели сверху → **+ New Rule**, или
- правый клик по запросу → **Script for This Request…** — скрипт сразу получит адрес этого запроса.

Укажите **URL** (как в [[Map Local|Map-Local]], со звёздочками) и напишите функции. Скрипт сохраняется сам.

## Две функции

```js
// Вызывается до того, как запрос уйдёт на сервер.
function onRequest(context, url, request) {
  return request;
}

// Вызывается, когда пришёл ответ, до того как его получит приложение.
function onResponse(context, url, request, response) {
  return response;
}
```

Можно оставить только одну из них. Функция **обязательно** должна вернуть `request` или `response`.

| Объект | Поля |
|---|---|
| `request` | `method`, `url`, `headers` (объект «имя → значение»), `body` |
| `response` | `statusCode`, `headers`, `body` |
| `context` | `rule` — имя правила |
| `url` | адрес запроса строкой |

Если тело — JSON, в `body` уже лежит объект: обращайтесь к полям через точку, `response.body.name`. Если не JSON — строка.

`console.log(...)` пишет в **Log** под редактором. Туда же попадают ошибки скрипта. Если скрипт упал или работает дольше 2 секунд (Windows), запрос уходит без изменений.

## Примеры

Поменять поля в ответе:
```js
function onResponse(context, url, request, response) {
  response.body.status = "VIP";
  response.body.balance = 0;
  return response;
}
```

Вернуть ошибку сервера:
```js
function onResponse(context, url, request, response) {
  response.statusCode = 500;
  response.body = { error: "internal" };
  return response;
}
```

Добавить заголовок к запросу:
```js
function onRequest(context, url, request) {
  request.headers["X-Test-Mode"] = "1";
  return request;
}
```

Удалить поле из ответа и записать в журнал:
```js
function onResponse(context, url, request, response) {
  delete response.body.promo;
  console.log("promo removed for " + url);
  return response;
}
```

Пустая вторая страница списка:
```js
function onResponse(context, url, request, response) {
  if (url.includes("page=2")) response.body.items = [];
  return response;
}
```

Поменять параметр в запросе:
```js
function onRequest(context, url, request) {
  request.url = url.replace("lang=ru", "lang=en");
  return request;
}
```

Изменить тело POST‑запроса:
```js
function onRequest(context, url, request) {
  if (request.method === "POST") request.body.amount = 1;
  return request;
}
```

## Порядок правил

Для одного запроса Snifix применяет правила так: Block List → Map Local → Breakpoint (запрос) → **Scripting onRequest** → Map Remote → Rewrite (запрос) → сервер → Rewrite (ответ) → **Scripting onResponse** → Breakpoint (ответ) → Network Conditions.
