Ставит в очередь пакетное задание, которое переносит комментарии, страницы и связанные записи с одного urlId или домена на другой.
Миграции "urlId" соответствуют только точному urlId. Миграции "domain" выполняют поиск и замену значения внутри каждого urlId и url.
Опрашивайте GET /api/v1/batch-jobs/{batchJobId}: после завершения задание содержит результаты по каждой миграции и undoId.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| migrateAPIPagesData | MigrateAPIPagesData | Нет |  |

## Ответ

Возвращает: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример migratePages'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
    echo "Задание миграции поставлено в очередь: ", jobResponse.status
else:
  echo "Запрос на миграцию не выполнен: ", httpResponse.status
[inline-code-end]