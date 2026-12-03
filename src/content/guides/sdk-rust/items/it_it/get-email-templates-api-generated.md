## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| skip | f64 | No |  |

## Risposta

Restituisce: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_email_templates_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_email_templates'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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