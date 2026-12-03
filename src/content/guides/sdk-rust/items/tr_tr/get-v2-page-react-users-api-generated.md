## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| url_id | String | Evet |  |
| id | String | Evet |  |
| sso | String | Hayır |  |

## Yanıt

Döndürür: `GetV2PageReactUsersResponse`

## Örnek

[inline-code-attrs-start title = 'get_v2_page_react_users Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_page_react_users() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetV2PageReactUsersParams {
        tenant_id: "acme-corp-tenant".to_string(),
        url_id: "news/article-42".to_string(),
        id: "48f2b3a7c9e1".to_string(),
        sso: Some("user-6f3d1a".to_string()),
    };

    let response = get_v2_page_react_users(&configuration, params).await?;
    println!(" Retrieved {} page react users", response.users.len());

    Ok(())
}
[inline-code-end]