Encola un trabajo por lotes que revierte cada migración de un trabajo migrate-pages, del más reciente al más antiguo. Disponible durante 90 días.
Los registros modificados desde la migración se dejan intactos, por lo que una edición posterior nunca se sobrescribe.
Sondee GET /api/v1/batch-jobs/{batchJobId} para obtener los recuentos de restaurados/omitidos.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| undo_id | String | Sí |  |

## Respuesta

Devuelve: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de undo_page_migrations'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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