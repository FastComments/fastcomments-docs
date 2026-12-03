Postavlja batch posao koji poništava svaku migraciju iz jednog migrate-pages posla, od najnovije ka najstarijoj. Dostupno 90 dana.
Zapisi promenjeni od migracije se ne diraju, tako da kasnija izmena nikada nije pregazana.
Anketirajte GET /api/v1/batch-jobs/{batchJobId} za brojeve vraćenih/preskočenih zapisa.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| undoId | string | Ne |  |

## Odgovor

Vraća: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Primer

[inline-code-attrs-start title = 'undoPageMigrations primer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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