## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| url_id | String | 是 |  |
| sso | String | 否 |  |
| include_user_info | models::PageReactIncludeUserInfo | 否 |  |

## 响应

返回：`GetV1PageLikes`

## 示例

[inline-code-attrs-start title = 'get_v1_page_likes 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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