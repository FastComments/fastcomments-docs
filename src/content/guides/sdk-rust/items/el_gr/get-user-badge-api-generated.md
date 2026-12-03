## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`ApiGetUserBadgeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_user_badge'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetUserBadgeParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("verified-contributor"),
};

let badge_status = get_user_badge(&configuration, params).await?;

let badge: ApiUserBadge = badge_status.badge.unwrap_or_default();
println!("Badge name: {}", badge.name);
[inline-code-end]