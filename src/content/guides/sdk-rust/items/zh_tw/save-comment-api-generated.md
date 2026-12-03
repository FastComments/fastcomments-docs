## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| create_comment_params | models::CreateCommentParams | 是 |  |
| is_live | bool | 否 |  |
| do_spam_check | bool | 否 |  |
| send_emails | bool | 否 |  |
| populate_notifications | bool | 否 |  |

## 回應

回傳:[`ApiSaveCommentResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_save_comment_response.rs)

## 範例

[inline-code-attrs-start title = 'save_comment 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let create_comment_params = models::CreateCommentParams {
    url: "https://example.com/news/article/2024-trends".to_string(),
    page_id: Some("news/article/2024-trends".to_string()),
    comment: "Really enjoyed this article! Any plans for a follow-up piece?".to_string(),
    user_name: Some("jane_doe".to_string()),
    user_email: Some("jane.doe@example.com".to_string()),
    ..Default::default()
};

let params = SaveCommentParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_comment_params,
    is_live: Some(true),
    do_spam_check: Some(true),
    send_emails: Some(true),
    populate_notifications: Some(false),
};

let response: ApiSaveCommentResponse = save_comment(&configuration, params).await?;
let comment = response.comment.unwrap();
println!("Saved comment: {:?}", comment.id);
[inline-code-end]