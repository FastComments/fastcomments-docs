Queues a batch job that moves comments, pages and related records from one urlId or domain to another.
"urlId" migrations only match the exact urlId. "domain" migrations find/replace the value inside every urlId and url.
Poll GET /api/v1/batch-jobs/{batchJobId}: once it is done it carries per-migration results and an undoId.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| migrate_api_pages_data | models::MigrateApiPagesData | Yes |  |

## Response

Returns: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Example

[inline-code-attrs-start title = 'migrate_pages Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
