Tek bir toplu işin (batch job) durumu, ilerlemesi ve tamamlandığında sonucu.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| id | string | Evet |  |

## Yanıt

Döndürür: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobAPIResponse.h)

## Örnek

[inline-code-attrs-start title = 'getBatchJob Örneği'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t batchJobId = U("batch-job-abc-789");

api->getBatchJob(tenantId, batchJobId)
    .then([](std::shared_ptr<GetBatchJobAPIResponse> response) {
        if (response && response->status == U("success")) {
            const auto& job = response->batchJob;
            std::wcout << U("Batch job status: ") << job->status << std::endl;
            std::wcout << U("Items processed: ") << job->itemsProcessed << std::endl;
        } else {
            std::wcout << U("Failed to retrieve batch job") << std::endl;
        }
    })
    .wait();
[inline-code-end]