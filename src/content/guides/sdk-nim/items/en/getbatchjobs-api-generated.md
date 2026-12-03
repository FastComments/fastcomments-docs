The tenant's batch jobs (imports, exports, page migrations...), newest first.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| options | GetBatchJobsOptions | No |  |

## Response

Returns: [`Option[GetBatchJobsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_jobs_api_response.nim)

## Example

[inline-code-attrs-start title = 'getBatchJobs Example'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getBatchJobs(
  tenantId = "my-tenant-123"
)

if response.isSome:
  for job in response.get().jobs:
    echo "Job ID: ", job.id
else:
  echo "No batch jobs found"
[inline-code-end]
