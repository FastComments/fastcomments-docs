## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| user_id | String | No |  |
| badge_id | String | No |  |
| displayed_on_comments | bool | No |  |
| limit | f64 | No |  |
| skip | f64 | No |  |

## Risposta

Restituisce: [`ApiGetUserBadgesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badges_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_user_badges'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration: configuration::Configuration = configuration::Configuration::default();

let params = GetUserBadgesParams {
    tenant_id: String::from("acme-corp-tenant"),
    user_id: Some(String::from("user_8f3a9b21c4")),
    badge_id: Some(String::from("badge_top_commenter")),
    displayed_on_comments: Some(true),
    limit: Some(20.0),
    skip: Some(0.0),
};

let badges: ApiGetUserBadgesResponse = get_user_badges(&configuration, params).await?;

for badge in badges.badges.unwrap_or_default() {
    println!("Badge: {} ({})", badge.name, badge.badge_id);
}
[inline-code-end]