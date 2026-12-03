De batchtaken van de tenant (imports, exports, paginamigraties...), nieuwste eerst.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | const GetBatchJobsOptions& | Ja |  |

## Response

Geeft terug: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobsAPIResponse.h)

## Voorbeeld

[inline-code-attrs-start title = 'getBatchJobs Voorbeeld'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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