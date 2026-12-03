Οι εργασίες δέσμης (batch jobs) του tenant (εισαγωγές, εξαγωγές, μεταφορές σελίδων...), με τις νεότερες πρώτα.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| options | const GetBatchJobsOptions& | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobsAPIResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getBatchJobs'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetBatchJobsOptions options;
options.limit = 50;
options.status = utility::string_t(UT("completed"));

api->getBatchJobs(utility::string_t(UT("my-tenant-123")), options)
    .then([](std::shared_ptr<GetBatchJobsAPIResponse> response) {
        if (response && response->success) {
            for (const auto& job : response->jobs) {
                std::wcout << UT("Job ID: ") << job->id << std::endl;
            }
        } else {
            std::wcerr << UT("Failed to retrieve batch jobs") << std::endl;
        }
    })
    .wait();
[inline-code-end]