Accoda un job batch che sposta commenti, pagine e record correlati da un urlId o dominio a un altro.
Le migrazioni per "urlId" corrispondono solo all'urlId esatto. Le migrazioni per "domain" eseguono ricerca/sostituzione del valore all'interno di ogni urlId e url.
Interroga GET /api/v1/batch-jobs/{batchJobId}: una volta completato, contiene i risultati per ogni migrazione e un undoId.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| migrateAPIPagesData | MigrateAPIPagesData | Sì |  |

## Risposta

Restituisce: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di migratePages'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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