De batch-taken van de tenant (imports, exports, paginamigraties...), nieuwste eerst.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | GetBatchJobsOptions | Nee |  |

## Response

Geeft terug: [`Option[GetBatchJobsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_jobs_api_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'getBatchJobs Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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