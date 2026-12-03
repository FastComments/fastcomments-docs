Uvrsti paketno opravilo, ki obrne vsako migracijo iz enega migrate-pages opravila, od najnovejše naprej. Na voljo 90 dni.
Zapisi, spremenjeni od migracije, ostanejo nedotaknjeni, tako da kasnejša sprememba ni nikoli prepisana.
Anketiraj GET /api/v1/batch-jobs/{batchJobId} za število obnovljenih/izpuščenih.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| undo_id | String | Da |  |

## Odgovor

Vrne: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer undo_page_migrations'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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