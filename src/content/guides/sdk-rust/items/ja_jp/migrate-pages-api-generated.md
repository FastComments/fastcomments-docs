ある urlId またはドメインから別の urlId またはドメインへ、コメント、ページ、および関連レコードを移動するバッチジョブをキューに入れます。
"urlId" の移行は完全に一致する urlId のみを対象とします。"domain" の移行は、すべての urlId と url 内の値を検索して置換します。
GET /api/v1/batch-jobs/{batchJobId} をポーリングしてください。完了すると、移行ごとの結果と undoId が含まれます。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| migrate_api_pages_data | models::MigrateApiPagesData | はい |  |

## レスポンス

戻り値: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## 例

[inline-code-attrs-start title = 'migrate_pages の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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