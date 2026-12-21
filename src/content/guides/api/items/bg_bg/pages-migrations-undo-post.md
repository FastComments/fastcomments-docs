[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този маршрут отменя всяка миграция от една задача [`POST /api/v1/pages/migrations`](#pages-migrations-post). Вземете `undoId` от завършената задача за миграция чрез [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). Едно `undoId` може да се използва в продължение на 90 дни и само веднъж.

Отмяната се изпълнява като пакетна задача, също като миграцията, а отговорът съдържа нейния `batchJobId`. Когато задачата приключи, нейният `pageMigrationUndoResult` съобщава:

- `restored`: записи, върнати към стойностите им отпреди миграцията.
- `skipped`: записи, оставени непокътнати, защото са били променени след миграцията или вече не съществуват. По-късна редакция никога не се презаписва.
- `notRestorable`: записи, изтрити от миграцията при обединяване на две страници или при премахване на дублирани реакции на страница. Те не могат да бъдат възстановени.

Миграциите се отменят от най-новата към най-старата, така че верига като `a` към `b`, последвана от `b` към `c`, се разгъва обратно до `a`. Задача за миграция, прекъснала по средата, също може да бъде отменена, което връща промените, направени преди прекъсването.

Подреждането на отмяна не струва нищо. Когато задачата приключи, се таксува `1` кредит на `1000` възстановени записи, с минимум `1`.

[inline-code-attrs-start title = 'Пример с cURL за отмяна на миграции на страници'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката за отмяна на миграции на страници'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора за отмяна на миграции на страници'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Включва се при неуспех.
     * undo-not-found (404): няма миграция с този undoId или е на повече от 90 дни.
     * already-undone (409) и undo-in-progress (409): миграцията вече е отменена или отмяната ѝ е в опашка или се изпълнява.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Включва се при неуспех. **/
    reason?: string
    /** Подайте на GET /api/v1/batch-jobs/:id за напредък и резултат. **/
    batchJobId?: string
}
[inline-code-end]