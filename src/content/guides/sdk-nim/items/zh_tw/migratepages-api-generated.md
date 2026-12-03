排隊一個批次工作，將留言、頁面及相關記錄從一個 urlId 或網域遷移到另一個。
「urlId」遷移僅比對完全相同的 urlId。「domain」遷移則會在每個 urlId 和 url 中進行查找與替換。
輪詢 GET /api/v1/batch-jobs/{batchJobId}：完成後會包含每次遷移的結果以及一個 undoId。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| migrateAPIPagesData | MigrateAPIPagesData | 否 |  |

## 回應

回傳:[`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## 範例

[inline-code-attrs-start title = 'migratePages 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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