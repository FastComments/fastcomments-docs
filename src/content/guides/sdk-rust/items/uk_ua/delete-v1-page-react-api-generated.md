## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| url_id | String | Так |  |
| sso | String | Ні |  |

## Відповідь

Повертає: `CreateV1PageReact`

## Приклад

[inline-code-attrs-start title = 'Приклад delete_v1_page_react'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = DeleteV1PageReactParams {
    tenant_id: "acme-corp-tenant".to_string(),
    url_id: "news/article-12345".to_string(),
    sso: Some("eyJhbGciOiJIUzI1NiJ9.user-session-token".to_string()),
};

let deleted_page_reaction = delete_v1_page_react(&configuration, params).await?;
println!("Page reaction deleted: {:?}", deleted_page_reaction);
[inline-code-end]