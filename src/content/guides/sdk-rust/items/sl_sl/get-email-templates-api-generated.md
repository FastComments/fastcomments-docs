## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| skip | f64 | Ne |  |

## Odgovor

Vrne: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_email_templates_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer za get_email_templates'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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