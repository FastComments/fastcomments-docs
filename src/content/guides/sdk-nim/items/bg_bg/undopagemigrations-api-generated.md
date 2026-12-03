Поставя на опашка пакетна задача, която обръща всяка миграция от една migrate-pages задача, започвайки от най-новата. Налично за 90 дни.
Записите, променени след миграцията, не се засягат, така че по-късна редакция никога не се презаписва.
Анкетирайте GET /api/v1/batch-jobs/{batchJobId} за броя на възстановените/пропуснатите.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| undoId | string | Не |  |

## Отговор

Връща: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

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