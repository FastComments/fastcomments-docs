## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| user_id | String | Non |  |
| badge_id | String | Non |  |
| displayed_on_comments | bool | Non |  |
| limit | f64 | Non |  |
| skip | f64 | Non |  |

## Réponse

Retourne : [`ApiGetUserBadgesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badges_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple get_user_badges'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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