Enfileira um job em lote que move comentários, páginas e registros relacionados de um urlId ou domínio para outro.
Migrações por "urlId" correspondem apenas ao urlId exato. Migrações por "domain" fazem localizar/substituir do valor dentro de cada urlId e url.
Consulte GET /api/v1/batch-jobs/{batchJobId}: quando concluído, ele contém os resultados por migração e um undoId.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| migrateAPIPagesData | MigrateAPIPagesData | Não |  |

## Resposta

Retorna: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de migratePages'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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