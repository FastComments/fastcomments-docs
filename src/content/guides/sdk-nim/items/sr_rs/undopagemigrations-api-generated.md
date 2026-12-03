Стави у ред посао који поништава сваку миграцију из једног migrate-pages посла, од најновије. Доступно 90 дана.
Записи измењени од миграције се не дирају, тако да каснија измена никада неће бити преписана.
Питајте GET /api/v1/batch-jobs/{batchJobId} за бројач враћених/прескочених.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| undoId | string | Не |  |

## Одговор

Враћа: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Пример

[inline-code-attrs-start title = 'undoPageMigrations пример'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.undoPageMigrations(
  tenantId = "my-tenant-123",
  undoId = "migration-undo-abc456"
)

if response.isSome:
  let migrationJob = response.get()
  echo "Migration job queued: ", migrationJob
else:
  echo "Failed to undo page migrations: ", httpResponse.status
[inline-code-end]