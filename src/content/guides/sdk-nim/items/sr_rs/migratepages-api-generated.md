Поставља batch посао који премешта коментаре, странице и повезане записе са једног urlId или домена на други.
Миграције за "urlId" поклапају само тачан urlId. Миграције за "domain" врше замену вредности унутар сваког urlId и url.
Позовите GET /api/v1/batch-jobs/{batchJobId}: када се заврши, садржи резултате по миграцији и undoId.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| migrateAPIPagesData | MigrateAPIPagesData | Не |  |

## Одговор

Враћа: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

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