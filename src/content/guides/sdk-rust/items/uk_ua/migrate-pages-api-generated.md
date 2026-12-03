Ставить у чергу пакетне завдання, яке переміщує коментарі, сторінки та пов'язані записи з одного urlId або домену на інший.
Міграції "urlId" збігаються лише з точним urlId. Міграції "domain" виконують пошук/заміну значення в кожному urlId та url.
Опитуйте GET /api/v1/batch-jobs/{batchJobId}: коли завдання завершиться, воно міститиме результати кожної міграції та undoId.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| migrate_api_pages_data | models::MigrateApiPagesData | Так |  |

## Відповідь

Повертає: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад migrate_pages'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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