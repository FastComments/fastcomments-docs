ある urlId またはドメインから別の urlId またはドメインへ、コメント、ページ、および関連レコードを移動するバッチジョブをキューに入れます。
"urlId" の移行は完全に一致する urlId のみを対象とします。"domain" の移行は、すべての urlId と url 内の値を検索/置換します。
GET /api/v1/batch-jobs/{batchJobId} をポーリングしてください。完了すると、移行ごとの結果と undoId が含まれます。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| migrateAPIPagesData | MigrateAPIPagesData | いいえ |  |

## レスポンス

戻り値: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## 例

[inline-code-attrs-start title = 'migratePages の例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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