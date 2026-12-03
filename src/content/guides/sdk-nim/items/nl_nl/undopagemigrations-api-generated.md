Zet een batchtaak in de wachtrij die elke migratie van één migrate-pages-taak ongedaan maakt, nieuwste eerst. 90 dagen beschikbaar.
Records die sinds de migratie zijn gewijzigd worden met rust gelaten, dus een latere bewerking wordt nooit overschreven.
Poll GET /api/v1/batch-jobs/{batchJobId} voor de herstelde/overgeslagen aantallen.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| undoId | string | Nee |  |

## Response

Retourneert: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'undoPageMigrations Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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