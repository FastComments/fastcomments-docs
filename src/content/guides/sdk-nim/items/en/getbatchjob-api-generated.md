Status, progress and, once done, the result of one batch job.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| id | string | No |  |

## Response

Returns: [`Option[GetBatchJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_job_api_response.nim)

## Example

[inline-code-attrs-start title = 'getBatchJob Example'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
