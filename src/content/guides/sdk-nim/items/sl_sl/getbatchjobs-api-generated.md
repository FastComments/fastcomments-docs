Paketna opravila najemnika (uvozi, izvozi, migracije strani ...), najnovejša najprej.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| options | GetBatchJobsOptions | Ne |  |

## Odgovor

Vrne: [`Option[GetBatchJobsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_jobs_api_response.nim)

## Primer

[inline-code-attrs-start title = 'Primer getBatchJobs'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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