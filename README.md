# ai-api-testing

API-регресія публічного [Swagger Petstore v3](https://petstore3.swagger.io/) (OpenAPI 1.0.27) на Postman і Newman.

## Що перевіряє колекція

`collections/petstore-collection.json` (Postman Collection v2.1) проходить повний цикл життя пета:

| # | Запит | Що перевіряється |
|---|---|---|
| 1 | `POST /pet` — Create pet | статус 200, JSON, схема Pet, у відповіді ті самі дані, що надіслані |
| 2 | `GET /pet/{petId}` — Get pet | статус 200, JSON, схема Pet, збережені дані збігаються зі створеними |
| 3 | `PUT /pet` — Update pet | статус 200, JSON, схема Pet, змінені name і status, id не змінився |
| 4 | `GET /pet/{petId}` — Get updated pet | статус 200, схема Pet, оновлення збережено |
| 5 | `DELETE /pet/{petId}` — Delete pet | статус 200 |
| 6 | `GET /pet/{petId}` — Verify deletion | статус 404 |

- Очікувані статуси й схема взяті з OpenAPI-документа: <https://petstore3.swagger.io/api/v3/openapi.json>.
- `baseUrl` — змінна колекції (за замовчуванням `https://petstore3.swagger.io/api/v3`).
- Унікальні `petId`, ім'я, категорія й теги генеруються в pre-request першого запиту; фіксованих тестових даних немає.
- Колекція прибирає за собою: крок 5 видаляє створеного пета, крок 6 перевіряє видалення і очищає змінні прогону.

## Як запустити локально

Потрібен Node.js 18+.

```bash
npx newman@6 run collections/petstore-collection.json \
  -r cli,json --reporter-json-export results/newman-report.json
```

Інший сервер (наприклад, локальний Petstore):

```bash
npx newman@6 run collections/petstore-collection.json --env-var baseUrl=http://localhost:8080/api/v3
```

## Структура

```
collections/   Postman-колекція
results/       JSON-результати Newman (не комітяться)
reports/       HTML-звіти (не комітяться)
```

## Відомі обмеження

- Petstore — спільний публічний сервер: інші користувачі можуть змінювати дані, а сам сервер буває недоступний. Унікальний `petId` зменшує ризик конфліктів.
- Специфікація оголошує OAuth2 (`petstore_auth`), але сервер його не вимагає; колекція працює без авторизації.
- Якщо прогін перервати посередині, створений пет залишиться на сервері.
