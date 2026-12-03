## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| id | String | Yes |  |

## Response

Returns: [`ApiGetUserBadgeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_response.rs)

## Example

[inline-code-attrs-start title = 'get_user_badge Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetUserBadgeParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("verified-contributor"),
};

let badge_status = get_user_badge(&configuration, params).await?;

let badge: ApiUserBadge = badge_status.badge.unwrap_or_default();
println!("Badge name: {}", badge.name);
[inline-code-end]
