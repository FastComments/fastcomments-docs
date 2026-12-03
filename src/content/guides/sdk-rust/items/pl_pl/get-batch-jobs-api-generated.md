Zadania wsadowe dzierżawy (importy, eksporty, migracje stron...), od najnowszych.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| status | String | Nie |  |
| skip | i32 | Nie |  |

## Odpowiedź

Zwraca: [`GetBatchJobsApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_batch_jobs_api_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład get_batch_jobs'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_batch_jobs() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetBatchJobsParams {
        tenant_id: String::from("acme-corp-tenant"),
        status: Some(String::from("pending")),
        skip: Some(0),
    };

    let response: GetBatchJobsApiResponse = get_batch_jobs(&configuration, params).await?;

    for job in response.jobs.iter() {
        println!("job: {} ({})", job.id, job.status);
    }

    Ok(())
}
[inline-code-end]