## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| url_id | String | Так |  |
| id | String | Так |  |
| title | String | Ні |  |
| sso | String | Ні |  |

## Відповідь

Повертає: `CreateV1PageReact`

## Приклад

[inline-code-attrs-start title = 'Приклад create_v2_page_react'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = CreateV2PageReactParams {
    tenant_id: "acme-corp-tenant".to_string(),
    url_id: "news/article".to_string(),
    id: "page-9821".to_string(),
    title: Some("Company News: Q4 Update".to_string()),
    sso: Some("sso-token-9f8b7c6d".to_string()),
};

let created_page = create_v2_page_react(&configuration, params).await?;
println!("Created page: {:?}", created_page.id);
[inline-code-end]