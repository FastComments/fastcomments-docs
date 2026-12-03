Postavlja batch posao koji poništava svaku migraciju iz jednog migrate-pages posla, počevši od najnovijih. Dostupno 90 dana.
Zapisi promenjeni od migracije se ne diraju, tako da kasnija izmena nikada neće biti prebrisana.
Osluškujte GET /api/v1/batch-jobs/{batchJobId} za broj vraćenih/preskočenih zapisa.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| undoId | string | Da |  |

## Odgovor

Vraća: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Primer

[inline-code-attrs-start title = 'undoPageMigrations primer'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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