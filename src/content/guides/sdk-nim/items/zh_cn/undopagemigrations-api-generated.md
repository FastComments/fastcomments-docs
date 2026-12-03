将一个批处理任务加入队列，该任务会按从新到旧的顺序撤销某个 migrate-pages 任务的每一次迁移。此功能可用 90 天。
迁移之后发生变更的记录不会被改动，因此后续的编辑永远不会被覆盖。
轮询 GET /api/v1/batch-jobs/{batchJobId} 以获取已恢复/已跳过的数量。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| undoId | string | 否 |  |

## 响应

返回：[`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## 示例

[inline-code-attrs-start title = 'undoPageMigrations 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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