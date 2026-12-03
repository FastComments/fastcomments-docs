Queues a batch job that moves comments, pages and related records from one urlId or domain to another.
"urlId" migrations only match the exact urlId. "domain" migrations find/replace the value inside every urlId and url.
Poll GET /api/v1/batch-jobs/{batchJobId}: once it is done it carries per-migration results and an undoId.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| migrateAPIPagesData | MigrateAPIPagesData | No |  |

## Response

Returns: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Example

[inline-code-attrs-start title = 'migratePages Example'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
