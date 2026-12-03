Les tâches par lots du tenant (imports, exports, migrations de pages...), les plus récentes d'abord.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| status | String | Non |  |
| skip | i32 | Non |  |

## Réponse

Retourne : [`GetBatchJobsApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_batch_jobs_api_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple get_batch_jobs'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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