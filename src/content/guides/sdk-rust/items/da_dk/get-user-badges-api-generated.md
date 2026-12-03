## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| user_id | String | Nej |  |
| badge_id | String | Nej |  |
| displayed_on_comments | bool | Nej |  |
| limit | f64 | Nej |  |
| skip | f64 | Nej |  |

## Svar

Returnerer: [`ApiGetUserBadgesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badges_response.rs)

## Eksempel

[inline-code-attrs-start title = 'get_user_badges Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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