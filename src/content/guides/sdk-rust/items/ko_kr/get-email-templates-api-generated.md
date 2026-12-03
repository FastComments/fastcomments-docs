## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| skip | f64 | 아니요 |  |

## 응답

반환값: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_email_templates_response.rs)

## 예제

[inline-code-attrs-start title = 'get_email_templates 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_templates() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetEmailTemplatesParams {
        tenant_id: String::from("acme-corp-tenant"),
        skip: Some(0.0),
    };

    let response: GetEmailTemplatesResponse = get_email_templates(&configuration, params).await?;

    if let Some(templates) = &response.templates {
        for template in templates {
            println!("Template: {} ({})", template.name, template.id);
        }
    }

    Ok(())
}
[inline-code-end]