Sætter et batch-job i kø, der flytter kommentarer, sider og relaterede poster fra én urlId eller domæne til et andet.
"urlId"-migrationer matcher kun den præcise urlId. "domain"-migrationer finder/erstatter værdien i hver urlId og url.
Poll GET /api/v1/batch-jobs/{batchJobId}: når det er færdigt, indeholder det resultater for hver migration og et undoId.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| migrateAPIPagesData | MigrateAPIPagesData | Nej |  |

## Svar

Returnerer: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Eksempel

[inline-code-attrs-start title = 'migratePages Eksempel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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