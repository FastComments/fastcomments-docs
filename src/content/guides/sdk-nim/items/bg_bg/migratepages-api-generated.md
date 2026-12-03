Нарежда batch задача, която премества коментари, страници и свързани записи от един urlId или домейн към друг.
Миграциите по "urlId" съвпадат само с точния urlId. Миграциите по "domain" търсят/заместват стойността във всеки urlId и url.
Анкетирайте GET /api/v1/batch-jobs/{batchJobId}: когато задачата приключи, тя съдържа резултати за всяка миграция и undoId.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| migrateAPIPagesData | MigrateAPIPagesData | Не |  |

## Отговор

Връща: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за migratePages'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (migrationResponse, httpResponse) = client.migratePages(
  tenantId = "my-tenant-123",
  migrateAPIPagesData = MigrateAPIPagesData(
    pages: @["news/article-title", "blog/my-post"],
    overwritePages: true
  )
)

if httpResponse.status == "200 OK":
  if migrationResponse.isSome:
    let jobResponse = migrationResponse.get()
    echo "Migration job queued: ", jobResponse.status
else:
  echo "Migration request failed: ", httpResponse.status
[inline-code-end]