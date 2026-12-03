## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| create_comment_params | Vec<models::CreateCommentParams> | 예 |  |
| is_live | bool | 아니요 |  |
| do_spam_check | bool | 아니요 |  |
| send_emails | bool | 아니요 |  |
| populate_notifications | bool | 아니요 |  |

## 응답

반환값: `Vec<models::SaveCommentsBulkResponse>`

## 예제

[inline-code-attrs-start title = 'save_comments_bulk 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let create_comment_params = vec![
    models::CreateCommentParams {
        url: String::from("news/rust-1-80-release"),
        title: String::from("Rust 1.80 Release Notes"),
        comment: String::from("Great release, loving the async improvements!"),
        user_email: Some(String::from("jane.doe@example.com")),
        user_name: Some(String::from("jane_doe")),
        user_mention_info: None,
        user_hash_tag_info: None,
        poll_input: None,
        ..Default::default()
    },
];

let params = SaveCommentsBulkParams {
    tenant_id: String::from("acme-corp-tenant"),
    create_comment_params,
    is_live: Some(true),
    do_spam_check: Some(true),
    send_emails: Some(false),
    populate_notifications: Some(true),
};

let saved_comments: Vec<models::SaveCommentsBulkResponse> =
    save_comments_bulk(&configuration, params).await?;

for response in saved_comments {
    println!("Saved comment id: {}", response.comment_id);
}
[inline-code-end]