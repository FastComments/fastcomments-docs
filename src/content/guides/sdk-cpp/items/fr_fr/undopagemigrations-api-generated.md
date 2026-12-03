Met en file d'attente un traitement par lots qui annule toutes les migrations d'un job migrate-pages, de la plus récente à la plus ancienne. Disponible pendant 90 jours.
Les enregistrements modifiés depuis la migration ne sont pas touchés, une modification ultérieure n'est donc jamais écrasée.
Interrogez GET /api/v1/batch-jobs/{batchJobId} pour obtenir les compteurs restaurés/ignorés.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| undoId | string | Oui |  |

## Réponse

Retourne : [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple undoPageMigrations'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t undoId = U("migration-undo-5f4d3c2b1a");

api->undoPageMigrations(tenantId, undoId)
    .then([](std::shared_ptr<QueuePageMigrationJobAPIResponse> response) {
        if (response->getStatus() == U("success")) {
            std::wcout << U("Undo migration job queued") << std::endl;
        } else {
            std::wcout << U("Failed to queue undo job") << std::endl;
        }
    })
    .wait();
[inline-code-end]