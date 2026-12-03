Tek bir toplu işin (batch job) durumu, ilerlemesi ve tamamlandığında sonucu.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| id | String | Evet |  |

## Yanıt

Döndürür: [`GetBatchJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_batch_job_api_response.rs)

## Örnek

[inline-code-attrs-start title = 'get_batch_job Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_batch_job_demo() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetBatchJobParams {
        tenant_id: String::from("acme-corp-tenant"),
        id: String::from("batch-2024-11-15-migration-7f3a9c"),
    };

    let response: GetBatchJobApiResponse = get_batch_job(&configuration, params).await?;

    if let Some(job) = response.batch_job {
        println!("Job status: {:?}", job.status);
        if let Some(results) = job.page_migration_results {
            for result in results.iter() {
                if let Some(counts) = &result.undo_counts {
                    println!("Undone comments: {:?}", counts.comments);
                }
            }
        }
    }

    Ok(())
}
[inline-code-end]