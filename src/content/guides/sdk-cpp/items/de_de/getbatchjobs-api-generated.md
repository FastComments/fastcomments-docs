Die Batch-Jobs des Tenants (Importe, Exporte, Seitenmigrationen...), neueste zuerst.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | const GetBatchJobsOptions& | Ja |  |

## Antwort

Gibt zurück: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobsAPIResponse.h)

## Beispiel

[inline-code-attrs-start title = 'getBatchJobs Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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