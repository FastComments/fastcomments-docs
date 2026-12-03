Kiracının toplu işleri (içe aktarmalar, dışa aktarmalar, sayfa geçişleri...), en yeniden eskiye doğru sıralı.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| options | GetBatchJobsOptions | Hayır |  |

## Yanıt

Döndürür: [`Option[GetBatchJobsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_jobs_api_response.nim)

## Örnek

[inline-code-attrs-start title = 'getBatchJobs Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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