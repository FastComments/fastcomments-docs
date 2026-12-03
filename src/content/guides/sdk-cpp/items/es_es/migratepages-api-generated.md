Pone en cola un trabajo por lotes que mueve comentarios, páginas y registros relacionados de un urlId o dominio a otro.
Las migraciones por "urlId" solo coinciden con el urlId exacto. Las migraciones por "domain" buscan/reemplazan el valor dentro de cada urlId y url.
Consulte con GET /api/v1/batch-jobs/{batchJobId}: una vez completado, incluye los resultados de cada migración y un undoId.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| migrateAPIPagesData | MigrateAPIPagesData | Sí |  |

## Respuesta

Devuelve: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de migratePages'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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