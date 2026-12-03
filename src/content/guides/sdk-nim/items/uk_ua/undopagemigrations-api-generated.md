Ставить у чергу пакетне завдання, яке скасовує кожну міграцію з одного завдання migrate-pages, починаючи з найновіших. Доступно протягом 90 днів.
Записи, змінені після міграції, не змінюються, тому пізніше редагування ніколи не буде перезаписано.
Опитуйте GET /api/v1/batch-jobs/{batchJobId} для отримання кількості відновлених/пропущених записів.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| undoId | string | Ні |  |

## Відповідь

Повертає: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад undoPageMigrations'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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