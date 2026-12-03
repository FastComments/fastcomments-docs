Pone en cola un trabajo por lotes que revierte cada migración de un trabajo migrate-pages, del más reciente al más antiguo. Disponible durante 90 días.
Los registros modificados desde la migración se dejan intactos, por lo que una edición posterior nunca se sobrescribe.
Sondee GET /api/v1/batch-jobs/{batchJobId} para ver los conteos de restaurados/omitidos.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| undoId | string | Sí |  |

## Respuesta

Devuelve: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de undoPageMigrations'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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