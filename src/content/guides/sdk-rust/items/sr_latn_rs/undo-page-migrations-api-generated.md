Postavlja batch posao koji poništava svaku migraciju iz jednog migrate-pages posla, od najnovije ka najstarijoj. Dostupno 90 dana.
Zapisi promenjeni od migracije se ne diraju, tako da kasnija izmena nikada neće biti prebrisana.
Osluškujte GET /api/v1/batch-jobs/{batchJobId} za brojače vraćenih/preskočenih zapisa.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| undo_id | String | Da |  |

## Odgovor

Vraća: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Primer

[inline-code-attrs-start title = 'undo_page_migrations primer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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