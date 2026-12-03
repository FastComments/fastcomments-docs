Met en file d'attente un traitement par lots qui annule chaque migration d'un job migrate-pages, du plus récent au plus ancien. Disponible pendant 90 jours.
Les enregistrements modifiés depuis la migration ne sont pas touchés, afin qu'une modification ultérieure ne soit jamais écrasée.
Interrogez GET /api/v1/batch-jobs/{batchJobId} pour obtenir les compteurs restaurés/ignorés.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| undoId | string | Non |  |

## Réponse

Retourne : [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple undoPageMigrations'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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