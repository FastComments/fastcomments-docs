Mette in coda un job batch che annulla ogni migrazione di un job migrate-pages, partendo dalla più recente. Disponibile per 90 giorni.
I record modificati dopo la migrazione non vengono toccati, quindi una modifica successiva non viene mai sovrascritta.
Interroga GET /api/v1/batch-jobs/{batchJobId} per i conteggi ripristinati/saltati.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| undoId | string | No |  |

## Risposta

Restituisce: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di undoPageMigrations'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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