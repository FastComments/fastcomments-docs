Met en file d'attente un traitement par lots qui déplace les commentaires, les pages et les enregistrements associés d'un urlId ou d'un domaine vers un autre.
Les migrations par "urlId" ne correspondent qu'au urlId exact. Les migrations par "domaine" recherchent/remplacent la valeur dans chaque urlId et url.
Interrogez GET /api/v1/batch-jobs/{batchJobId} en GET : une fois terminé, il contient les résultats par migration et un undoId.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| migrateAPIPagesData | MigrateAPIPagesData | Non |  |

## Réponse

Retourne : [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple de migratePages'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (migrationResponse, httpResponse) = client.migratePages(
  tenantId = "my-tenant-123",
  migrateAPIPagesData = MigrateAPIPagesData(
    pages: @["news/article-title", "blog/my-post"],
    overwritePages: true
  )
)

if httpResponse.status == "200 OK":
  if migrationResponse.isSome:
    let jobResponse = migrationResponse.get()
    echo "Migration job queued: ", jobResponse.status
else:
  echo "Migration request failed: ", httpResponse.status
[inline-code-end]