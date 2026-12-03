## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| skip | f64 | Нет |  |

## Ответ

Возвращает: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_email_templates_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример get_email_templates'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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