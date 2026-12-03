## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| url_id | String | 아니요 |  |
| user_id | String | 아니요 |  |
| start_date | String | 아니요 |  |
| question_id | String | 아니요 |  |
| question_ids | String | 아니요 |  |
| skip | f64 | 아니요 |  |

## 응답

반환값: [`GetQuestionResultsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_results_response.rs)

## 예제

[inline-code-attrs-start title = 'get_question_results 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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