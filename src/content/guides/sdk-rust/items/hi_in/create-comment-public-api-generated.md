## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| url_id | String | हाँ |  |
| broadcast_id | String | हाँ |  |
| comment_data | models::CommentData | हाँ |  |
| session_id | String | नहीं |  |
| sso | String | नहीं |  |
| locale | String | नहीं |  |

## प्रतिक्रिया

रिटर्न: [`SaveCommentsResponseWithPresence`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_comments_response_with_presence.rs)

## उदाहरण

[inline-code-attrs-start title = 'create_comment_public उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let comment_data = models::CommentData {
    content: "This is a great article, thanks for sharing!".to_string(),
    url_id: "news/best-rust-practices-2024".to_string(),
    page_id: None,
    mentions: None,
    hash_tags: None,
    poll: None,
    parent_comment_id: None,
    anonymous: Some(false),
};

let params = CreateCommentPublicParams {
    tenant_id: "acme-corp-tenant".to_string(),
    url_id: "news/best-rust-practices-2024".to_string(),
    broadcast_id: "live-qa-session-789".to_string(),
    comment_data,
    session_id: Some("sess_9f8e7d6c5b4a".to_string()),
    sso: Some("sso-token-jwt-payload-here".to_string()),
    locale: Some("en-US".to_string()),
};

let response: models::SaveCommentsResponseWithPresence =
    create_comment_public(&configuration, params).await?;

println!("Comment status: {:?}", response.status);
[inline-code-end]