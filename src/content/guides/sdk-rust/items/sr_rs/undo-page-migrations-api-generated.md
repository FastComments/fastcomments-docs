Стави у ред batch посао који обрће сваку миграцију из једног migrate-pages посла, од најновије. Доступно 90 дана.
Записи промењени од миграције се не дирају, тако да каснија измена никада неће бити прегазена.
Питај GET /api/v1/batch-jobs/{batchJobId} за бројеве враћених/прескочених.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| undo_id | String | Да |  |

## Одговор

Враћа: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Пример

[inline-code-attrs-start title = 'undo_page_migrations пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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