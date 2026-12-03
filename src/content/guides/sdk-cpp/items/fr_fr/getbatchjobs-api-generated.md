Les tâches par lot du tenant (imports, exports, migrations de pages...), les plus récentes d'abord.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| options | const GetBatchJobsOptions& | Oui |  |

## Réponse

Retourne : [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobsAPIResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple de getBatchJobs'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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