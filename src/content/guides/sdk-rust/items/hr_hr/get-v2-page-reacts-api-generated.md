## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| url_id | String | Da |  |
| sso | String | Ne |  |
| include_user_info | models::PageReactIncludeUserInfo | Ne |  |

## Odgovor

Vraća: `GetV2PageReacts`

## Primjer

[inline-code-attrs-start title = 'get_v2_page_reacts Primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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