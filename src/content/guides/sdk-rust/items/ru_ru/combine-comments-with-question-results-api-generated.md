## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| question_id | String | Нет |  |
| question_ids | Vec<String> | Нет |  |
| url_id | String | Нет |  |
| start_date | chrono::DateTime<chrono::FixedOffset> | Нет |  |
| force_recalculate | bool | Нет |  |
| min_value | f64 | Нет |  |
| max_value | f64 | Нет |  |
| limit | f64 | Нет |  |

## Ответ

Возвращает: [`CombineQuestionResultsWithCommentsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/combine_question_results_with_comments_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример combine_comments_with_question_results'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_question_results_with_comments(
    configuration: &configuration::Configuration,
) -> Result<CombineQuestionResultsWithCommentsResponse, Error> {
    let params = CombineCommentsWithQuestionResultsParams {
        tenant_id: "acme-corp-tenant".to_string(),
        question_id: Some("qtr-2024-survey-ratings".to_string()),
        question_ids: Some(vec![
            "qtr-2024-survey-ratings".to_string(),
            "qtr-2024-feature-feedback".to_string(),
        ]),
        url_id: Some("news/article/annual-report-2024".to_string()),
        start_date: Some(chrono::DateTime::parse_from_rfc3339("2024-01-01T00:00:00Z")?),
        force_recalculate: Some(false),
        min_value: Some(1.0),
        max_value: Some(5.0),
        limit: Some(25.0),
    };

    combine_comments_with_question_results(configuration, params).await
}
[inline-code-end]