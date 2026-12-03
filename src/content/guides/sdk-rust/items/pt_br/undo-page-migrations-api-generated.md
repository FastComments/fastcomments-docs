Enfileira um job em lote que reverte cada migração de um job migrate-pages, do mais recente para o mais antigo. Disponível por 90 dias.
Os registros alterados desde a migração são deixados intactos, para que uma edição posterior nunca seja sobrescrita.
Consulte GET /api/v1/batch-jobs/{batchJobId} para obter as contagens de restaurados/ignorados.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| undo_id | String | Sim |  |

## Resposta

Retorna: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de undo_page_migrations'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn undo_page_migration_example(
    configuration: &configuration::Configuration,
) -> Result<(), Error> {
    let params = UndoPageMigrationsParams {
        tenant_id: String::from("acme-corp-tenant"),
        undo_id: String::from("migration-undo-2024-05-18-001"),
    };

    let response = undo_page_migrations(configuration, params).await?;
    println!("queued: {:?}", response);

    Ok(())
}
[inline-code-end]