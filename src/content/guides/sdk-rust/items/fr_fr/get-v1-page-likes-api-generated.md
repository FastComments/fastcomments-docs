## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| url_id | String | Oui |  |
| sso | String | Non |  |
| include_user_info | models::PageReactIncludeUserInfo | Non |  |

## Réponse

Retourne : `GetV1PageLikes`

## Exemple

[inline-code-attrs-start title = 'Exemple get_v1_page_likes'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_page_likes() -> Result<(), Error> {
    let params = GetV1PageLikesParams {
        tenant_id: "acme-corp-tenant".to_string(),
        url_id: "news/article/rust-1-80-release".to_string(),
        sso: Some("eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.user-token".to_string()),
        include_user_info: Some(models::PageReactIncludeUserInfo::All),
    };

    let likes = get_v1_page_likes(&configuration, params).await?;
    println!("Page has {} likes", likes.count);
    Ok(())
}
[inline-code-end]