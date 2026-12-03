Die Batch-Jobs des Tenants (Importe, Exporte, Seitenmigrationen...), neueste zuerst.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | GetBatchJobsOptions | Nein |  |

## Antwort

Gibt zurück: [`Option[GetBatchJobsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_jobs_api_response.nim)

## Beispiel

[inline-code-attrs-start title = 'getBatchJobs Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getBatchJobs(
  tenantId = "my-tenant-123"
)

if response.isSome:
  for job in response.get().jobs:
    echo "Job ID: ", job.id
else:
  echo "Keine Batch-Jobs gefunden"
[inline-code-end]