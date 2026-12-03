Uvrsti paketno opravilo, ki razveljavi vse migracije iz enega opravila migrate-pages, od najnovejše naprej. Na voljo 90 dni.
Zapisi, spremenjeni od migracije naprej, ostanejo nespremenjeni, tako da kasnejše urejanje ni nikoli prepisano.
Za število obnovljenih/izpuščenih poizveduj GET /api/v1/batch-jobs/{batchJobId}.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| undoId | string | Da |  |

## Odziv

Vrne: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer za undoPageMigrations'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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