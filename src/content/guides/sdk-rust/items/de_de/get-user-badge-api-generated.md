## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| id | String | Ja |  |

## Antwort

Gibt zurück: [`ApiGetUserBadgeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_response.rs)

## Beispiel

[inline-code-attrs-start title = 'get_user_badge Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetUserBadgeParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("verified-contributor"),
};

let badge_status = get_user_badge(&configuration, params).await?;

let badge: ApiUserBadge = badge_status.badge.unwrap_or_default();
println!("Badge name: {}", badge.name);
[inline-code-end]