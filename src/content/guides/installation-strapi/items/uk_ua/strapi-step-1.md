У Strapi 5 документ об'єднує чернеткову та опубліковану версії запису для кожної локалі, а REST API ідентифікує документ за його `documentId`. Використання `documentId` як ID гілки FastComments зберігає коментарі прив'язаними до запису, коли змінюються його slug, заголовок або URL.

Фронтенд зазвичай завантажує запис за його slug. Приклади в цьому посібнику використовують колекційний тип із множинним API ID `articles` та полем `slug`. Замініть їх на назви вашого власного типу вмісту та поля.

[inline-code-attrs-start title = 'Пошук запису за slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Відповідь містить знайдені записи в масиві `data`. Кожен запис включає свій `documentId`:

[inline-code-attrs-start title = 'Відповідь'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

Використовуйте `data[0].documentId` як ID гілки. Не використовуйте числовий `id`: у Strapi 5 він відрізняється між локалями одного документа.

#### Доступ до REST API

Типи вмісту за замовчуванням є приватними. Щоб дозволити фронтенду читати записи, виконайте одну з таких дій:

- В адміністративній панелі відкрийте Users & Permissions plugin > Roles, відредагуйте роль Public, увімкніть дію `find` для типу вмісту та натисніть Save.
- Створіть токен Read-only у Settings > Global settings > API Tokens і надсилайте його в заголовку `Authorization: Bearer <token>`. Надсилайте токен лише з серверного коду, щоб він не був доступний браузерам.

#### Опублікований вміст і локалі

REST API повертає опубліковану версію документів, якщо запит не встановлює `status=draft`. `documentId` однаковий для чернеткової та опублікованої версій.

Усі локалі документа мають спільний `documentId`, тому кожна локаль запису показує одну й ту саму гілку коментарів. Щоб мати окрему гілку для кожної локалі, об'єднайте два значення, наприклад `documentId + '-' + locale`.

#### Strapi 4

У Strapi 4 відповідь REST API не містить `documentId`. Кожен запис має числовий `id`, а його поля вкладені під `attributes`. Використовуйте `data[0].id` як ID гілки та читайте поля з `data[0].attributes`.