單一批次工作的狀態、進度,以及完成後的結果。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 否 |  |

## 回應

回傳:[`Option[GetBatchJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_job_api_response.nim)

## 範例

[inline-code-attrs-start title = 'getBatchJob 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getBatchJob(
  tenantId = "my-tenant-123",
  id = "batch-job-abc456"
)

if response.isSome:
  let batchJob = response.get()
  echo "Batch job retrieved successfully"
else:
  echo "Batch job not found, status: ", httpResponse.status
[inline-code-end]