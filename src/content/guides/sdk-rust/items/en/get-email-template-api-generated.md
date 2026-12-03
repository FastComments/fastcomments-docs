## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| id | String | Yes |  |

## Response

Returns: [`GetEmailTemplateResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_email_template_response.rs)

## Example

[inline-code-attrs-start title = 'get_email_template Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
