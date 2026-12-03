Пакетні завдання тенанта (імпорти, експорти, міграції сторінок...), від найновіших до найстаріших.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| status | String | Ні |  |
| skip | i32 | Ні |  |

## Відповідь

Повертає: [`GetBatchJobsApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_batch_jobs_api_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад get_batch_jobs'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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