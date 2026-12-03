Postavlja batch posao koji premešta komentare, stranice i povezane zapise sa jednog urlId ili domena na drugi.
Migracije "urlId" podudaraju samo tačan urlId. Migracije "domain" vrše find/replace vrednosti unutar svakog urlId i url.
Pozivajte GET /api/v1/batch-jobs/{batchJobId}: kada je posao završen, sadrži rezultate po migraciji i undoId.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| migrate_api_pages_data | models::MigrateApiPagesData | Da |  |

## Odgovor

Vraća: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Primer

[inline-code-attrs-start title = 'migrate_pages Primer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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