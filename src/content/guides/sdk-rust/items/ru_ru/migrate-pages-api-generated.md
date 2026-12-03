Ставит в очередь пакетное задание, которое переносит комментарии, страницы и связанные записи с одного urlId или домена на другой.
Миграции "urlId" соответствуют только точному urlId. Миграции "domain" выполняют поиск/замену значения внутри каждого urlId и url.
Опрашивайте GET /api/v1/batch-jobs/{batchJobId}: после завершения задание содержит результаты по каждой миграции и undoId.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| migrate_api_pages_data | models::MigrateApiPagesData | Да |  |

## Ответ

Возвращает: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример migrate_pages'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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