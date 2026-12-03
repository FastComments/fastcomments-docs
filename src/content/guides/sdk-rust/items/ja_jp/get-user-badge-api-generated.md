## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| id | String | はい |  |

## レスポンス

戻り値: [`ApiGetUserBadgeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_response.rs)

## 例

[inline-code-attrs-start title = 'get_user_badge の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetUserBadgeParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("verified-contributor"),
};

let badge_status = get_user_badge(&configuration, params).await?;

let badge: ApiUserBadge = badge_status.badge.unwrap_or_default();
println!("Badge name: {}", badge.name);
[inline-code-end]