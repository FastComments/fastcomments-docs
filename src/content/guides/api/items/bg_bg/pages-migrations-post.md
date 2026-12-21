[api-resource-header-start name = 'Миграции на страници'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този маршрут премества коментари и страници от един `urlId` или домейн към друг, по същия начин като [инструмента за миграция на домейни](/guide-migrations.html#migrating-domains) в таблото за управление. Могат да се изпращат до 100 миграции на заявка. Те се изпълняват в посочения ред, така че `a` към `b`, последвано от `b` към `c`, работи.

Всяка миграция има `type`:

- `urlId` премества страницата, чийто `urlId` е точно `from`. `post-1` не съвпада с `post-10`.
- `domain` търси и заменя `from` във всеки `urlId` и `url`, и обновява `domain` на всеки коментар. И двете стойности трябва да са домейни, като `old.example.com`.

Коментарите, страницата, реакциите на страницата, гласовете, известията и абонаментите се преместват. Ако вече съществува страница на `to`, двете страници се обединяват.

Миграцията се изпълнява като пакетна задача. Отговорът съдържа `batchJobId`. Извиквайте [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id), за да следите напредъка ѝ. Когато задачата приключи, тя има резултат за всяка миграция и `undoId`, който можете да подадете на [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) в рамките на 90 дни.

Заявката се валидира, преди нещо да бъде поставено в опашка. Ако някоя миграция е невалидна, цялата заявка се проваля с `422` и нищо не се изпълнява.

Поставянето на миграция в опашка не струва нищо. Когато задачата приключи, се таксува `1` кредит на `1000` мигрирани коментара, с минимум `1`.

[inline-code-attrs-start title = 'Пример с cURL за миграции на страници'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура на заявката за миграции на страници'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Изпълняват се в посочения ред. Максимум 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Максимум 1000 символа. Началните и крайните интервали се премахват. **/
    from: string
    /** Трябва да е различно от "from". Максимум 1000 символа. **/
    to: string
    /** "urlId" съвпада само с точния urlId. "domain" търси и заменя стойността във всеки urlId и url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора за миграции на страници'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Включва се при неуспех. За invalid-migration това посочва индекса на първата невалидна миграция. **/
    reason?: string
    /** Подайте на GET /api/v1/batch-jobs/:id за напредък и резултат. **/
    batchJobId?: string
}
[inline-code-end]

#### Бележки

- Задачите за един tenant се изпълняват по една наведнъж, най-старата първа. Втората миграция изчаква първата да приключи.
- `PATCH /api/v1/pages/:id` с нов `urlId` променя само страницата, а не нейните коментари. Използвайте този маршрут, за да преместите коментарите на страница.