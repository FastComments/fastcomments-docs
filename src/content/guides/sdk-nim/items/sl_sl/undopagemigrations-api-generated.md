Uvrsti paketno opravilo, ki obrne vsako migracijo iz enega opravila migrate-pages, od najnovejše naprej. Na voljo 90 dni.
Spremembe, zapisane po migraciji, ostanejo nedotaknjene, tako da kasnejše urejanje ni nikoli prepisano.
Anketiraj GET /api/v1/batch-jobs/{batchJobId} za število obnovljenih/izpuščenih.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| undoId | string | Ne |  |

## Odgovor

Vrne: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Primer

[inline-code-attrs-start title = 'Primer undoPageMigrations'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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