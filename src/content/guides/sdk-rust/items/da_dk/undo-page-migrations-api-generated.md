Sætter et batch-job i kø, der tilbagefører hver migration fra ét migrate-pages-job, nyeste først. Tilgængeligt i 90 dage.
Poster, der er ændret siden migrationen, efterlades urørte, så en senere redigering aldrig bliver overskrevet.
Poll GET /api/v1/batch-jobs/{batchJobId} for de gendannede/sprungne-over antal.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| undo_id | String | Ja |  |

## Svar

Returnerer: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Eksempel

[inline-code-attrs-start title = 'undo_page_migrations Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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