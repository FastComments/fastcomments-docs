Met en file d'attente une tâche par lots qui déplace les commentaires, les pages et les enregistrements associés d'un urlId ou domaine vers un autre.
Les migrations "urlId" ne correspondent qu'au urlId exact. Les migrations "domain" recherchent/remplacent la valeur dans chaque urlId et url.
Interrogez GET /api/v1/batch-jobs/{batchJobId} en GET : une fois terminée, elle contient les résultats par migration et un undoId.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| migrateAPIPagesData | MigrateAPIPagesData | Oui |  |

## Réponse

Retourne : [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple migratePages'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");

auto migrateData = std::make_shared<MigrateAPIPagesData>();
migrateData->setPages({ U("https://example.com/blog/post-1"), U("https://example.com/blog/post-2") });
migrateData->setUrlId(U("url-id-9876"));

api->migratePages(tenantId, migrateData)
    .then([](std::shared_ptr<QueuePageMigrationJobAPIResponse> response) {
        if (response->getStatus() == U("success")) {
            std::wcout << U("Migration job queued") << std::endl;
        } else {
            std::wcerr << U("Failed to queue migration job") << std::endl;
        }
    })
    .wait();
[inline-code-end]