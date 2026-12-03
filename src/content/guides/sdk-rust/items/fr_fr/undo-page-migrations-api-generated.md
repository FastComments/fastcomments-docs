Met en file d'attente un traitement par lots qui annule chaque migration d'un job migrate-pages, du plus récent au plus ancien. Disponible pendant 90 jours.
Les enregistrements modifiés depuis la migration sont laissés intacts, afin qu'une modification ultérieure ne soit jamais écrasée.
Interrogez GET /api/v1/batch-jobs/{batchJobId} pour obtenir les compteurs restaurés/ignorés.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| undo_id | String | Oui |  |

## Réponse

Retourne : [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple undo_page_migrations'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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