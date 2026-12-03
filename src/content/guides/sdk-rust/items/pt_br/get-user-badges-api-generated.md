## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| user_id | String | Não |  |
| badge_id | String | Não |  |
| displayed_on_comments | bool | Não |  |
| limit | f64 | Não |  |
| skip | f64 | Não |  |

## Resposta

Retorna: [`ApiGetUserBadgesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badges_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_user_badges'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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