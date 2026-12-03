Status, Fortschritt und, sobald abgeschlossen, das Ergebnis eines Batch-Jobs.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Nein |  |

## Antwort

Gibt zurück: [`Option[GetBatchJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_job_api_response.nim)

## Beispiel

[inline-code-attrs-start title = 'getBatchJob Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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