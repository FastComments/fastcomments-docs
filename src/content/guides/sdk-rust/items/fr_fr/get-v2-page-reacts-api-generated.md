## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| url_id | String | Oui |  |
| sso | String | Non |  |
| include_user_info | models::PageReactIncludeUserInfo | Non |  |

## Réponse

Retourne : `GetV2PageReacts`

## Exemple

[inline-code-attrs-start title = 'Exemple de get_v2_page_reacts'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_page_reacts() -> Result<(), Error> {
    let params = GetV2PageReactsParams {
        tenant_id: String::from("acme-corp-tenant"),
        url_id: String::from("news/article-2024-launch"),
        sso: Some(String::from("sso-token-from-jwt")),
        include_user_info: Some(models::PageReactIncludeUserInfo::All),
    };

    let reacts = get_v2_page_reacts(&configuration, params).await?;
    println!("{:#?}", reacts);

    Ok(())
}
[inline-code-end]