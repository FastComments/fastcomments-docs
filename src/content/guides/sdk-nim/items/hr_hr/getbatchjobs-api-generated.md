Grupni poslovi klijenta (uvozi, izvozi, migracije stranica...), od najnovijih.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| options | GetBatchJobsOptions | Ne |  |

## Odgovor

Vraća: [`Option[GetBatchJobsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_jobs_api_response.nim)

## Primjer

[inline-code-attrs-start title = 'getBatchJobs primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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