Status, postęp, a po zakończeniu wynik pojedynczego zadania wsadowego.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| id | string | Tak |  |

## Odpowiedź

Zwraca: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobAPIResponse.h)

## Przykład

[inline-code-attrs-start title = 'Przykład getBatchJob'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t batchJobId = U("batch-job-abc-789");

api->getBatchJob(tenantId, batchJobId)
    .then([](std::shared_ptr<GetBatchJobAPIResponse> response) {
        if (response && response->status == U("success")) {
            const auto& job = response->batchJob;
            std::wcout << U("Status zadania wsadowego: ") << job->status << std::endl;
            std::wcout << U("Przetworzone elementy: ") << job->itemsProcessed << std::endl;
        } else {
            std::wcout << U("Nie udało się pobrać zadania wsadowego") << std::endl;
        }
    })
    .wait();
[inline-code-end]