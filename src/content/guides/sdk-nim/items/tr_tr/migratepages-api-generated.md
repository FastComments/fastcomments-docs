Bir urlId veya domain'den diğerine yorumları, sayfaları ve ilgili kayıtları taşıyan bir toplu iş (batch job) kuyruğa alır.
"urlId" geçişleri yalnızca tam urlId ile eşleşir. "domain" geçişleri her urlId ve url içindeki değeri bulur/değiştirir.
GET /api/v1/batch-jobs/{batchJobId} uç noktasını yoklayın: işlem tamamlandığında geçiş başına sonuçlar ve bir undoId içerir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| migrateAPIPagesData | MigrateAPIPagesData | Hayır |  |

## Yanıt

Döndürür: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Örnek

[inline-code-attrs-start title = 'migratePages Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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