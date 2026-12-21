[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей маршрут переміщує коментарі та сторінки з одного `urlId` або домену на інший, так само як [інструмент міграції доменів](/guide-migrations.html#migrating-domains) у панелі керування. За один запит можна надіслати до 100 міграцій. Вони виконуються у вказаному порядку, тому `a` → `b`, а потім `b` → `c` працює.

Кожна міграція має `type`:

- `urlId` переміщує сторінку, чий `urlId` точно збігається з `from`. `post-1` не збігається з `post-10`.
- `domain` виконує пошук і заміну `from` у кожному `urlId` та `url`, а також оновлює `domain` кожного коментаря. Обидва значення мають бути доменами, наприклад `old.example.com`.

Коментарі, сторінка, реакції сторінки, голоси, сповіщення та підписки — все переміщується. Якщо сторінка вже існує за адресою `to`, дві сторінки об'єднуються.

Міграція виконується як пакетне завдання. Відповідь містить `batchJobId`. Опитуйте [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id), щоб стежити за прогресом. Після завершення завдання воно містить результат для кожної міграції та `undoId`, який можна передати в [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) протягом 90 днів.

Запит перевіряється перед тим, як щось потрапить у чергу. Якщо будь-яка міграція недійсна, весь запит завершується помилкою `422`, і нічого не виконується.

Постановка міграції в чергу нічого не коштує. Після завершення завдання вартість становить `1` кредит за кожні `1000` перенесених коментарів, з мінімумом `1`.

[inline-code-attrs-start title = 'Приклад cURL для міграції сторінок'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту міграції сторінок'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Виконуються у вказаному порядку. Максимум 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Максимум 1000 символів. Пробіли на початку та в кінці видаляються. **/
    from: string
    /** Має відрізнятися від "from". Максимум 1000 символів. **/
    to: string
    /** "urlId" збігається лише з точним urlId. "domain" виконує пошук і заміну значення в кожному urlId та url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді міграції сторінок'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Включається у разі помилки. Для invalid-migration вказує індекс першої недійсної міграції. **/
    reason?: string
    /** Передайте в GET /api/v1/batch-jobs/:id для прогресу та результату. **/
    batchJobId?: string
}
[inline-code-end]

#### Примітки

- Завдання для одного орендаря виконуються по одному, найстаріші першими. Друга міграція чекає завершення першої.
- `PATCH /api/v1/pages/:id` з новим `urlId` змінює лише сторінку, а не її коментарі. Використовуйте цей маршрут, щоб перемістити коментарі сторінки.