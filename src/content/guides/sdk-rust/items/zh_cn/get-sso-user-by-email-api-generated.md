## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| email | String | 是 |  |

## 响应

返回：[`GetSsoUserByEmailApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_sso_user_by_email_api_response.rs)

## 示例

[inline-code-attrs-start title = 'get_sso_user_by_email 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_sso_user_demo() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetSsoUserByEmailParams {
        tenant_id: "acme-corp-tenant".to_string(),
        email: "jane.doe@acmecorp.com".to_string(),
    };

    let response: GetSsoUserByEmailApiResponse =
        get_sso_user_by_email(&configuration, params).await?;

    if let Some(sso_user) = response.sso_user {
        println!(
            "SSO user {} has email {}",
            sso_user.id.unwrap_or_default(),
            sso_user.email.unwrap_or_default()
        );
    }

    Ok(())
}
[inline-code-end]