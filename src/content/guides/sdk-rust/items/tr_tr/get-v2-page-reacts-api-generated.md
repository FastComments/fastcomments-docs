## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| url_id | String | Evet |  |
| sso | String | Hayır |  |
| include_user_info | models::PageReactIncludeUserInfo | Hayır |  |

## Yanıt

Döndürür: `GetV2PageReacts`

## Örnek

[inline-code-attrs-start title = 'get_v2_page_reacts Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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