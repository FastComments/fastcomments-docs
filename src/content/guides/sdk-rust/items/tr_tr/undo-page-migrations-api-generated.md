Tek bir migrate-pages işinin tüm geçişlerini en yeniden başlayarak tersine çeviren bir toplu iş (batch job) kuyruğa alır. 90 gün boyunca kullanılabilir.
Geçişten sonra değişen kayıtlara dokunulmaz, böylece sonraki bir düzenleme asla üzerine yazılmaz.
Geri yüklenen/atlanan sayıları için GET /api/v1/batch-jobs/{batchJobId} uç noktasını yoklayın.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| undo_id | String | Evet |  |

## Yanıt

Döndürür: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Örnek

[inline-code-attrs-start title = 'undo_page_migrations Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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