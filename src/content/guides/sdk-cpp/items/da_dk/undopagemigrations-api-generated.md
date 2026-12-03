Sætter et batch-job i kø, der tilbagefører hver migration fra ét migrate-pages-job, nyeste først. Tilgængeligt i 90 dage.
Ændringer foretaget siden migrationen efterlades urørt, så en senere redigering aldrig bliver overskrevet.
Poll GET /api/v1/batch-jobs/{batchJobId} for at se antallet af gendannede/sprungne over.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| undoId | string | Ja |  |

## Svar

Returnerer: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Eksempel

[inline-code-attrs-start title = 'undoPageMigrations Eksempel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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