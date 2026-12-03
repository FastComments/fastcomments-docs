Uvrsti paketno opravilo, ki premakne komentarje, strani in povezane zapise z enega urlId ali domene na drugega.
Migracije "urlId" se ujemajo samo z natančnim urlId. Migracije "domain" poiščejo/zamenjajo vrednost znotraj vsakega urlId in url.
Poizvedite GET /api/v1/batch-jobs/{batchJobId}: ko je opravilo končano, vsebuje rezultate posameznih migracij in undoId.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| migrateAPIPagesData | MigrateAPIPagesData | Ne |  |

## Odgovor

Vrne: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Primer

[inline-code-attrs-start title = 'Primer migratePages'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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