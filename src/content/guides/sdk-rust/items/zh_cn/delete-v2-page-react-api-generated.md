## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| url_id | String | 是 |  |
| id | String | 是 |  |
| sso | String | 否 |  |

## 响应

返回：`CreateV1PageReact`

## 示例

[inline-code-attrs-start title = 'delete_v2_page_react 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn remove_page_reaction() -> Result<(), Error> {
    let params = DeleteV2PageReactParams {
        tenant_id: String::from("acme-corp-tenant"),
        url_id: String::from("news/article-1234"),
        id: String::from("64f8a1b2c3d4e5f6a7b8c9d0"),
        sso: Some(String::from("eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9")),
    };

    let response = delete_v2_page_react(&configuration, params).await?;
    println!("Reaction deleted: {:?}", response);

    Ok(())
}
[inline-code-end]