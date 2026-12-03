## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| create_comment_params | Vec<models::CreateCommentParams> | Ja |  |
| is_live | bool | Nein |  |
| do_spam_check | bool | Nein |  |
| send_emails | bool | Nein |  |
| populate_notifications | bool | Nein |  |

## Antwort

Gibt zurück: `Vec<models::SaveCommentsBulkResponse>`

## Beispiel

[inline-code-attrs-start title = 'save_comments_bulk Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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