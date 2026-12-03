## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| id | String | Yes |  |

## Response

Returns: [`GetSsoUserByIdApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_sso_user_by_id_api_response.rs)

## Example

[inline-code-attrs-start title = 'get_sso_user_by_id Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_sso_user() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetSsoUserByIdParams {
        tenant_id: "acme-corp-tenant".to_string(),
        id: "user-550e8400-e29b-41d4-a716-446655440000".to_string(),
    };

    let response: GetSsoUserByIdApiResponse =
        get_sso_user_by_id(&configuration, params).await?;

    if let Some(sso_user) = response.sso_user {
        println!("SSO user ID: {}", sso_user.id.unwrap_or_default());
    }

    Ok(())
}
[inline-code-end]
