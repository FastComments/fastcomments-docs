Enfileira um job em lote que reverte cada migração de um job migrate-pages, do mais recente para o mais antigo. Disponível por 90 dias.
Os registros alterados desde a migração são deixados intactos, então uma edição posterior nunca é sobrescrita.
Consulte GET /api/v1/batch-jobs/{batchJobId} para obter as contagens de restaurados/ignorados.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| undoId | string | Não |  |

## Resposta

Retorna: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de undoPageMigrations'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.undoPageMigrations(
  tenantId = "my-tenant-123",
  undoId = "migration-undo-abc456"
)

if response.isSome:
  let migrationJob = response.get()
  echo "Migration job queued: ", migrationJob
else:
  echo "Failed to undo page migrations: ", httpResponse.status
[inline-code-end]