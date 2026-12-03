Status, Fortschritt und, sobald abgeschlossen, das Ergebnis eines Batch-Jobs.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |

## Antwort

Gibt zurück: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobAPIResponse.h)

## Beispiel

[inline-code-attrs-start title = 'getBatchJob Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t batchJobId = U("batch-job-abc-789");

api->getBatchJob(tenantId, batchJobId)
    .then([](std::shared_ptr<GetBatchJobAPIResponse> response) {
        if (response && response->status == U("success")) {
            const auto& job = response->batchJob;
            std::wcout << U("Batch-Job-Status: ") << job->status << std::endl;
            std::wcout << U("Verarbeitete Elemente: ") << job->itemsProcessed << std::endl;
        } else {
            std::wcout << U("Batch-Job konnte nicht abgerufen werden") << std::endl;
        }
    })
    .wait();
[inline-code-end]