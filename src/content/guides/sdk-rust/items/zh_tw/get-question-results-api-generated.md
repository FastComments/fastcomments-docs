## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| url_id | String | 否 |  |
| user_id | String | 否 |  |
| start_date | String | 否 |  |
| question_id | String | 否 |  |
| question_ids | String | 否 |  |
| skip | f64 | 否 |  |

## 回應

回傳：[`GetQuestionResultsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_results_response.rs)

## 範例

[inline-code-attrs-start title = 'get_question_results 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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