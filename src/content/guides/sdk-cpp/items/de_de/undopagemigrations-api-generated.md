Stellt einen Batch-Job in die Warteschlange, der jede Migration eines migrate-pages-Jobs rückgängig macht, beginnend mit der neuesten. 90 Tage lang verfügbar.
Seit der Migration geänderte Datensätze bleiben unangetastet, sodass eine spätere Bearbeitung nie überschrieben wird.
Rufen Sie GET /api/v1/batch-jobs/{batchJobId} ab, um die Anzahl der wiederhergestellten/übersprungenen Einträge zu sehen.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| undoId | string | Ja |  |

## Antwort

Rückgabe: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Beispiel

[inline-code-attrs-start title = 'undoPageMigrations Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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