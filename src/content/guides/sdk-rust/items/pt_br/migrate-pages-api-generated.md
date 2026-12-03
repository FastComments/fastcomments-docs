Enfileira um job em lote que move comentários, páginas e registros relacionados de um urlId ou domínio para outro.
Migrações por "urlId" correspondem apenas ao urlId exato. Migrações por "domain" fazem localizar/substituir do valor dentro de cada urlId e url.
Consulte via GET /api/v1/batch-jobs/{batchJobId}: quando concluído, ele contém os resultados por migração e um undoId.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| migrate_api_pages_data | models::MigrateApiPagesData | Sim |  |

## Resposta

Retorna: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de migrate_pages'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let page_migration = models::PageMigration {
    page_id: Some("blog/post-123".to_string()),
    page_url: Some("https://example.com/blog/post-123".to_string()),
    page_title: Some("10 Tips for Better Workflows".to_string()),
};

let migrate_data = models::MigrateApiPagesData {
    pages_to_migrate: vec![page_migration],
    add_page_id_to_url: Some(false),
};

let params = MigratePagesParams {
    tenant_id: "acme-corp-tenant".to_string(),
    migrate_api_pages_data: migrate_data,
};

let response = migrate_pages(&configuration, params).await?;

println!("Migration job queued: {:?}", response);
[inline-code-end]