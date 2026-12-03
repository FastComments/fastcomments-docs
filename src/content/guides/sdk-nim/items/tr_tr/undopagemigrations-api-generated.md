Tek bir migrate-pages işinin tüm migrasyonlarını tersine çeviren bir toplu iş (batch job) kuyruğa alınır, en yeniden başlayarak. 90 gün boyunca kullanılabilir.
Migrasyondan sonra değişen kayıtlara dokunulmaz, böylece sonraki bir düzenleme asla üzerine yazılmaz.
Geri yüklenen/atlanan sayımlar için GET /api/v1/batch-jobs/{batchJobId} uç noktasını yoklayın.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| undoId | string | Hayır |  |

## Yanıt

Döndürür: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Örnek

[inline-code-attrs-start title = 'undoPageMigrations Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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