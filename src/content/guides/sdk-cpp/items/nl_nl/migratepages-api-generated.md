Plaatst een batchtaak in de wachtrij die opmerkingen, pagina's en gerelateerde records verplaatst van de ene urlId of domein naar het andere.
"urlId"-migraties matchen alleen de exacte urlId. "domain"-migraties zoeken/vervangen de waarde in elke urlId en url.
Poll GET /api/v1/batch-jobs/{batchJobId}: zodra deze klaar is, bevat deze per-migratie resultaten en een undoId.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| migrateAPIPagesData | MigrateAPIPagesData | Ja |  |

## Respons

Retourneert: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Voorbeeld

[inline-code-attrs-start title = 'migratePages Voorbeeld'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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