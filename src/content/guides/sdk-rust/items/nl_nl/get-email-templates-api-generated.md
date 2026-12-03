## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| skip | f64 | Nee |  |

## Response

Retourneert: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_email_templates_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'get_email_templates Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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