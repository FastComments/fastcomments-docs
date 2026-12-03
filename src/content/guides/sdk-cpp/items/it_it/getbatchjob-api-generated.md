Stato, avanzamento e, una volta completato, il risultato di un job batch.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| id | string | Sì |  |

## Risposta

Restituisce: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobAPIResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di getBatchJob'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t batchJobId = U("batch-job-abc-789");

api->getBatchJob(tenantId, batchJobId)
    .then([](std::shared_ptr<GetBatchJobAPIResponse> response) {
        if (response && response->status == U("success")) {
            const auto& job = response->batchJob;
            std::wcout << U("Stato del job batch: ") << job->status << std::endl;
            std::wcout << U("Elementi elaborati: ") << job->itemsProcessed << std::endl;
        } else {
            std::wcout << U("Impossibile recuperare il job batch") << std::endl;
        }
    })
    .wait();
[inline-code-end]