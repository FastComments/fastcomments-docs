[api-resource-header-start name = 'Миграции страниц'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Этот маршрут отменяет каждую миграцию из одного задания [`POST /api/v1/pages/migrations`](#pages-migrations-post). Получите `undoId` из завершённого задания миграции с помощью [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). `undoId` можно использовать в течение 90 дней, и только один раз.

Отмена выполняется как пакетное задание, так же как и миграция, и ответ содержит его `batchJobId`. Когда задание завершено, его `pageMigrationUndoResult` сообщает:

- `restored`: записи, возвращённые к значениям, которые были до миграции.
- `skipped`: записи, оставленные без изменений, потому что они изменились после миграции или больше не существуют. Более позднее редактирование никогда не перезаписывается.
- `notRestorable`: записи, удалённые миграцией при объединении двух страниц или при удалении дублирующихся реакций страниц. Их невозможно восстановить.

Миграции отменяются от новых к старым, поэтому цепочка вида `a` в `b`, за которой следует `b` в `c`, откатывается обратно к `a`. Задание миграции, завершившееся с ошибкой на полпути, всё равно можно отменить, что отменит изменения, внесённые до сбоя.

Постановка отмены в очередь ничего не стоит. Когда задание завершается, стоимость составляет `1` кредит за каждые `1000` восстановленных записей, с минимумом `1`.

[inline-code-attrs-start title = 'Пример cURL-запроса отмены миграций страниц'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса отмены миграций страниц'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа отмены миграций страниц'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Включается при ошибке.
     * undo-not-found (404): ни одна миграция не имеет этого undoId, или он старше 90 дней.
     * already-undone (409) и undo-in-progress (409): миграция уже отменена, или её отмена поставлена в очередь или выполняется.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Включается при ошибке. **/
    reason?: string
    /** Передайте в GET /api/v1/batch-jobs/:id для получения прогресса и результата. **/
    batchJobId?: string
}
[inline-code-end]