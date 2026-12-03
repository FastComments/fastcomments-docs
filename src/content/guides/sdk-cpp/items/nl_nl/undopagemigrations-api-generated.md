Zet een batchtaak in de wachtrij die elke migratie van één migrate-pages-taak ongedaan maakt, nieuwste eerst. 90 dagen beschikbaar.
Records die sinds de migratie zijn gewijzigd, worden met rust gelaten, dus een latere bewerking wordt nooit overschreven.
Poll GET /api/v1/batch-jobs/{batchJobId} voor de herstelde/overgeslagen aantallen.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| undoId | string | Ja |  |

## Response

Geeft terug: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Voorbeeld

[inline-code-attrs-start title = 'undoPageMigrations Voorbeeld'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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