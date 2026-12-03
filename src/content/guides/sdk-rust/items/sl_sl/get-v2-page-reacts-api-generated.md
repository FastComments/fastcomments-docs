## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| url_id | String | Da |  |
| sso | String | Ne |  |
| include_user_info | models::PageReactIncludeUserInfo | Ne |  |

## Odgovor

Vrne: `GetV2PageReacts`

## Primer

[inline-code-attrs-start title = 'Primer za get_v2_page_reacts'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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