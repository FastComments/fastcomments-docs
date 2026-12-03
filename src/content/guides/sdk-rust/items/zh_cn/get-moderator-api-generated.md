## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| id | String | 是 |  |

## 响应

返回：[`GetModeratorResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_moderator_response.rs)

## 示例

[inline-code-attrs-start title = 'get_moderator 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetModeratorParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "moderator-123456".to_string(),
};

let moderator_response = get_moderator(&configuration, params).await?;

if let Some(status) = moderator_response.status {
    if status == "success" {
        println!(
            "Fetched moderator: {:?}",
            moderator_response.moderator
        );
    }
}
[inline-code-end]