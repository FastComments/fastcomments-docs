Plaatst een batchtaak in de wachtrij die opmerkingen, pagina's en gerelateerde records verplaatst van de ene urlId of domein naar het andere.
"urlId"-migraties matchen alleen de exacte urlId. "domain"-migraties zoeken/vervangen de waarde in elke urlId en url.
Poll GET /api/v1/batch-jobs/{batchJobId}: zodra deze klaar is, bevat deze per-migratie resultaten en een undoId.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| migrateAPIPagesData | MigrateAPIPagesData | Nee |  |

## Respons

Geeft terug: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'migratePages Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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