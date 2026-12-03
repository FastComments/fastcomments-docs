Statut, progression et, une fois terminé, le résultat d'une tâche par lots.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| id | string | Oui |  |

## Réponse

Renvoie : [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobAPIResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple getBatchJob'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t batchJobId = U("batch-job-abc-789");

api->getBatchJob(tenantId, batchJobId)
    .then([](std::shared_ptr<GetBatchJobAPIResponse> response) {
        if (response && response->status == U("success")) {
            const auto& job = response->batchJob;
            std::wcout << U("Statut de la tâche par lots : ") << job->status << std::endl;
            std::wcout << U("Éléments traités : ") << job->itemsProcessed << std::endl;
        } else {
            std::wcout << U("Échec de la récupération de la tâche par lots") << std::endl;
        }
    })
    .wait();
[inline-code-end]