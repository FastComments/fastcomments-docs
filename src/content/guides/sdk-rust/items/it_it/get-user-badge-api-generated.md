## Parametri

| Nome | Tipo | Richiesto | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| id | String | Sì |  |

## Risposta

Restituisce: [`ApiGetUserBadgeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_user_badge'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetUserBadgeParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("verified-contributor"),
};

let badge_status = get_user_badge(&configuration, params).await?;

let badge: ApiUserBadge = badge_status.badge.unwrap_or_default();
println!("Badge name: {}", badge.name);
[inline-code-end]