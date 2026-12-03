하나의 migrate-pages 작업에서 생성된 모든 마이그레이션을 최신 것부터 되돌리는 배치 작업을 큐에 추가합니다. 90일 동안 사용할 수 있습니다.
마이그레이션 이후 변경된 레코드는 그대로 유지되므로, 이후의 편집 내용이 덮어쓰이지 않습니다.
복원/건너뜀 수를 확인하려면 GET /api/v1/batch-jobs/{batchJobId}를 폴링하세요.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| undo_id | String | 예 |  |

## 응답

반환값: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## 예제

[inline-code-attrs-start title = 'undo_page_migrations 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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