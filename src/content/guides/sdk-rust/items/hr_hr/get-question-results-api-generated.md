## Parametri

| Naziv | Vrsta | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| url_id | String | Ne |  |
| user_id | String | Ne |  |
| start_date | String | Ne |  |
| question_id | String | Ne |  |
| question_ids | String | Ne |  |
| skip | f64 | Ne |  |

## Odgovor

Vraća: [`GetQuestionResultsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_results_response.rs)

## Primjer

[inline-code-attrs-start title = 'get_question_results primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_question_results() -> Result<(), Error> {
    let params = GetQuestionResultsParams {
        tenant_id: "acme-corp-tenant".to_string(),
        url_id: Some("news/article".to_string()),
        user_id: Some("user-8421".to_string()),
        start_date: Some("2024-01-01".to_string()),
        question_id: Some("q-1023".to_string()),
        question_ids: None,
        skip: Some(0.0),
    };

    let results = get_question_results(&configuration, params).await?;
    println!("{:?}", results);
    Ok(())
}
[inline-code-end]