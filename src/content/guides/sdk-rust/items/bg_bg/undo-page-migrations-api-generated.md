Подава пакетна задача, която обръща всяка миграция от една migrate-pages задача, започвайки от най-новата. Налично в продължение на 90 дни.
Записите, променени след миграцията, не се засягат, така че по-късна редакция никога не се презаписва.
Анкетирайте GET /api/v1/batch-jobs/{batchJobId} за броя на възстановените/пропуснатите записи.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| undo_id | String | Да |  |

## Отговор

Връща: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Пример

[inline-code-attrs-start title = 'undo_page_migrations Пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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