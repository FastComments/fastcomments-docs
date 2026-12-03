## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| skip | f64 | 否 |  |

## 响应

返回：[`GetModeratorsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_moderators_response.rs)

## 示例

[inline-code-attrs-start title = 'get_moderators 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn list_moderators() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetModeratorsParams {
        tenant_id: String::from("acme-corp-tenant"),
        skip: Some(0.0),
    };

    let response: GetModeratorsResponse = get_moderators(&configuration, params).await?;

    for moderator in response.moderators.iter() {
        println!("Moderator: {}", moderator.name);
    }

    Ok(())
}
[inline-code-end]