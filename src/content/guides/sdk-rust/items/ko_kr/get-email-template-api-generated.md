## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| id | String | 예 |  |

## 응답

반환값: [`GetEmailTemplateResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_email_template_response.rs)

## 예제

[inline-code-attrs-start title = 'get_email_template 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_email_template_example() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetEmailTemplateParams {
        tenant_id: "acme-corp-tenant".to_string(),
        id: "new-comment-notification".to_string(),
    };

    let response: GetEmailTemplateResponse = get_email_template(&configuration, params).await?;
    let status = response.status;
    let template = response.custom_email_template;

    println!("template status: {}", status == "success");
    if let Some(subject) = template.subject {
        println!("template subject: {}", subject);
    }

    Ok(())
}
[inline-code-end]