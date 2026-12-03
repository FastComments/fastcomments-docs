## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| url_id | String | Не |  |
| user_id | String | Не |  |
| start_date | String | Не |  |
| question_id | String | Не |  |
| question_ids | String | Не |  |
| skip | f64 | Не |  |

## Отговор

Връща: [`GetQuestionResultsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_results_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за get_question_results'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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