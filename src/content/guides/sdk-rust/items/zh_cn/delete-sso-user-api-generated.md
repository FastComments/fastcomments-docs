## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| id | String | 是 |  |
| delete_comments | bool | 否 |  |
| comment_delete_mode | String | 否 |  |

## 响应

返回：[`DeleteSsoUserApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/delete_sso_user_api_response.rs)

## 示例

[inline-code-attrs-start title = 'delete_sso_user 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = DeleteSsoUserParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "user-8f3a21c4".to_string(),
    delete_comments: Some(true),
    comment_delete_mode: Some("hard-delete".to_string()),
};

let response: DeleteSsoUserApiResponse = delete_sso_user(&configuration, params).await?;
println!("Deleted SSO user: {:?}", response);
[inline-code-end]