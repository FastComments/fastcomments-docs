## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| url_id | String | हाँ |  |
| sso | String | नहीं |  |
| include_user_info | models::PageReactIncludeUserInfo | नहीं |  |

## प्रतिक्रिया

लौटाता है: `GetV1PageLikes`

## उदाहरण

[inline-code-attrs-start title = 'get_v1_page_likes उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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