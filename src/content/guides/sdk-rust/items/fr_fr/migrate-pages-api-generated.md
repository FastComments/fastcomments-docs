Met en file d'attente un traitement par lots qui déplace les commentaires, les pages et les enregistrements associés d'un urlId ou d'un domaine vers un autre.
Les migrations par "urlId" ne correspondent qu'au urlId exact. Les migrations par "domaine" recherchent/remplacent la valeur dans chaque urlId et url.
Interrogez GET /api/v1/batch-jobs/{batchJobId} en GET : une fois terminé, il contient les résultats par migration et un undoId.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| migrate_api_pages_data | models::MigrateApiPagesData | Oui |  |

## Réponse

Retourne : [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple migrate_pages'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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