Stellt einen Batch-Job in die Warteschlange, der jede Migration eines migrate-pages-Jobs rückgängig macht, beginnend mit der neuesten. 90 Tage lang verfügbar.
Seit der Migration geänderte Datensätze bleiben unangetastet, sodass eine spätere Bearbeitung nie überschrieben wird.
Fragen Sie GET /api/v1/batch-jobs/{batchJobId} ab, um die Anzahl der wiederhergestellten/übersprungenen Einträge zu erhalten.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| undoId | string | Nein |  |

## Antwort

Gibt zurück: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Beispiel

[inline-code-attrs-start title = 'undoPageMigrations Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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