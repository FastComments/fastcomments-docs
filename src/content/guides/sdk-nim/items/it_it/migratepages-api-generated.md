Accoda un job batch che sposta commenti, pagine e record correlati da un urlId o dominio a un altro.
Le migrazioni "urlId" corrispondono solo all'urlId esatto. Le migrazioni "domain" eseguono ricerca/sostituzione del valore all'interno di ogni urlId e url.
Interroga GET /api/v1/batch-jobs/{batchJobId}: una volta completato, contiene i risultati per ogni migrazione e un undoId.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| migrateAPIPagesData | MigrateAPIPagesData | No |  |

## Risposta

Restituisce: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di migratePages'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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