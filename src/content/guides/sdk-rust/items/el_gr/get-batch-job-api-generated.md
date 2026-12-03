Κατάσταση, πρόοδος και, μόλις ολοκληρωθεί, το αποτέλεσμα μιας εργασίας δέσμης (batch job).

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetBatchJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_batch_job_api_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_batch_job'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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