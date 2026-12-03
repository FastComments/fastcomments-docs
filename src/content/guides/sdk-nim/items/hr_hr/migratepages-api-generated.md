Postavlja batch posao koji premješta komentare, stranice i povezane zapise s jednog urlId ili domene na drugi.
"urlId" migracije podudaraju samo točan urlId. "domain" migracije pronalaze/zamjenjuju vrijednost unutar svakog urlId i url.
Pitajte GET /api/v1/batch-jobs/{batchJobId}: kada je gotov, sadrži rezultate po migraciji i undoId.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| migrateAPIPagesData | MigrateAPIPagesData | Ne |  |

## Odgovor

Vraća: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Primjer

[inline-code-attrs-start title = 'migratePages primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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