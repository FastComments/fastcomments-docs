Κατάσταση, πρόοδος και, όταν ολοκληρωθεί, το αποτέλεσμα μιας εργασίας batch.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| id | string | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobAPIResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getBatchJob'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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