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

З HTML-звітом (потрібен `npm install --global newman@6 newman-reporter-htmlextra@1`):

```bash
newman run collections/petstore-collection.json \
  -r cli,json,htmlextra \
  --reporter-json-export results/newman-report.json \
  --reporter-htmlextra-export reports/index.html
```

## Запуск у GitHub Actions

Workflow `.github/workflows/newman.yml` — "API regression (Newman)":

| Подія | Перевірка Jira | Регресія |
|---|---|---|
| push у `main` (змінилась колекція або workflow) | ні | так |
| ручний запуск (Actions → API regression (Newman) → Run workflow) | ні | так |
| ручний запуск з `jira_gate = true` | так | лише якщо є тікети Ready for QA |
| розклад: щопонеділка о 07:00 UTC | так | лише якщо є тікети Ready for QA |

Jobs:

- `jira-gate` — лише для розкладу і ручного запуску з `jira_gate = true`:
  - без секретів `JIRA_EMAIL` і `JIRA_API_TOKEN` падає з явною помилкою (scheduled run не пропускається мовчки);
  - перевіряє вхід через `/rest/api/3/myself` і падає, якщо це не справжній користувач (Jira може відповісти анонімно: 200 і 0 тікетів);
  - шукає тікети через `/rest/api/3/search/jql` з JQL `project = KAN AND labels = "api-testing" AND status = "Ready for QA"` і пише в summary запуску, від чийого імені виконано вхід, і знайдені тікети з посиланнями.
- `newman` — Node 20, newman@6, репортери cli, json і htmlextra; артефакти `newman-json-report` і `newman-html-report`.
- `publish-report` — публікує HTML-звіт на GitHub Pages для запусків з `main`, лише коли Newman справді відпрацював і створив звіт (також коли assertions падають).

Останній звіт: <https://oksanafay.github.io/ai-api-testing/>

### Секрети для перевірки Jira

| Секрет | Значення |
|---|---|
| `JIRA_EMAIL` | email, з яким ви входите в Atlassian (власник Jira-сайту) |
| `JIRA_API_TOKEN` | API-токен з <https://id.atlassian.com/manage-profile/security/api-tokens>, кнопка **Create API token** (не «with scopes») |

Додати з терміналу (потрібен авторизований `gh`), значення вводиться в прихованому запиті:

```bash
gh secret set JIRA_EMAIL -R OksanaFay/ai-api-testing
gh secret set JIRA_API_TOKEN -R OksanaFay/ai-api-testing
```

Або в GitHub: Settings → Secrets and variables → Actions → New repository secret.

API-токен Atlassian має строк дії: до його завершення створіть новий токен і оновіть `JIRA_API_TOKEN`.
Якщо в публічному репозиторії 60 днів немає активності, GitHub вимикає scheduled workflows — тоді увімкніть workflow знову на вкладці Actions.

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
