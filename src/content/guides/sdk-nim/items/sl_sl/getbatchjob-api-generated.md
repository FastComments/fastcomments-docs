Status, napredek in, ko je končano, rezultat ene paketne opravila (batch job).

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| id | string | Ne |  |

## Odgovor

Vrne: [`Option[GetBatchJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_job_api_response.nim)

## Primer

[inline-code-attrs-start title = 'Primer getBatchJob'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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