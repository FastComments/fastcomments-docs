[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Этот маршрут перемещает комментарии и страницы с одного `urlId` или домена на другой, так же как [инструмент миграции доменов](/guide-migrations.html#migrating-domains) в панели управления. За один запрос можно отправить до 100 миграций. Они выполняются в указанном порядке, поэтому `a` → `b`, а затем `b` → `c` работает корректно.

У каждой миграции есть `type`:

- `urlId` перемещает страницу, чей `urlId` точно совпадает с `from`. `post-1` не совпадает с `post-10`.
- `domain` выполняет поиск и замену `from` внутри каждого `urlId` и `url`, а также обновляет `domain` каждого комментария. Оба значения должны быть доменами, например `old.example.com`.

Комментарии, страница, реакции страницы, голоса, уведомления и подписки — всё перемещается. Если страница по адресу `to` уже существует, две страницы объединяются.

Миграция выполняется как пакетное задание. Ответ содержит `batchJobId`. Опрашивайте [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id), чтобы отслеживать прогресс. Когда задание завершено, оно содержит результат по каждой миграции и `undoId`, который можно передать в [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) в течение 90 дней.

Запрос проверяется до постановки чего-либо в очередь. Если какая-либо миграция недействительна, весь запрос завершается с ошибкой `422`, и ничего не выполняется.

Постановка миграции в очередь ничего не стоит. По завершении задания списывается `1` кредит за каждые `1000` перенесённых комментариев, минимум `1`.

[inline-code-attrs-start title = 'Пример cURL для миграций страниц'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура запроса миграций страниц'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Выполняются в указанном порядке. Не более 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Не более 1000 символов. Начальные и конечные пробелы удаляются. **/
    from: string
    /** Должно отличаться от "from". Не более 1000 символов. **/
    to: string
    /** "urlId" совпадает только с точным urlId. "domain" выполняет поиск и замену значения внутри каждого urlId и url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа миграций страниц'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Присутствует при ошибке. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Присутствует при ошибке. Для invalid-migration указывает индекс первой недействительной миграции. **/
    reason?: string
    /** Передайте в GET /api/v1/batch-jobs/:id для отслеживания прогресса и получения результата. **/
    batchJobId?: string
}
[inline-code-end]

#### Примечания

- Задания одного тенанта выполняются по одному за раз, начиная с самых старых. Вторая миграция ожидает завершения первой.
- `PATCH /api/v1/pages/:id` с новым `urlId` меняет только страницу, но не её комментарии. Используйте этот маршрут для перемещения комментариев страницы.