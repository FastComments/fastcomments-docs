## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| create_email_template_body | models::CreateEmailTemplateBody | はい |  |

## レスポンス

戻り値: [`CreateEmailTemplateResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_email_template_response.rs)

## 例

[inline-code-attrs-start title = 'create_email_template の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = CreateEmailTemplateParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_email_template_body: models::CreateEmailTemplateBody {
        name: "New Comment Notification".to_string(),
        email_template_type: "new-comment".to_string(),
        template: models::ApiCustomEmailTemplate {
            subject: "You have a new comment on \{{ page_url }}".to_string(),
            body: "<p>Hi \{{ user_name }}, a new comment was posted!</p>".to_string(),
            from_email: "notifications@acme-corp.com".to_string(),
            from_name: Some("Acme Corp Comments".to_string()),
        },
    },
};

let response = create_email_template(&configuration, params).await?;
println!("Created template with status: {:?}", response.status);
[inline-code-end]