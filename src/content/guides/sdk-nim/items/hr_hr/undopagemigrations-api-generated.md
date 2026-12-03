Postavlja batch posao koji poništava svaku migraciju iz jednog migrate-pages posla, od najnovije prema najstarijoj. Dostupno 90 dana.
Zapisi promijenjeni od migracije ostaju netaknuti, tako da kasnija izmjena nikada nije prebrisana.
Anketirajte GET /api/v1/batch-jobs/{batchJobId} za brojače obnovljenih/preskočenih.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| undoId | string | Ne |  |

## Odgovor

Vraća: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Primjer

[inline-code-attrs-start title = 'undoPageMigrations primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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