Pone en cola un trabajo por lotes que mueve comentarios, páginas y registros relacionados de un urlId o dominio a otro.
Las migraciones de "urlId" solo coinciden con el urlId exacto. Las migraciones de "domain" buscan/reemplazan el valor dentro de cada urlId y url.
Consulte mediante GET /api/v1/batch-jobs/{batchJobId}: una vez finalizado, contiene los resultados por migración y un undoId.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| migrateAPIPagesData | MigrateAPIPagesData | No |  |

## Respuesta

Devuelve: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de migratePages'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (migrationResponse, httpResponse) = client.migratePages(
  tenantId = "my-tenant-123",
  migrateAPIPagesData = MigrateAPIPagesData(
    pages: @["news/article-title", "blog/my-post"],
    overwritePages: true
  )
)

if httpResponse.status == "200 OK":
  if migrationResponse.isSome:
    let jobResponse = migrationResponse.get()
    echo "Migration job queued: ", jobResponse.status
else:
  echo "Migration request failed: ", httpResponse.status
[inline-code-end]