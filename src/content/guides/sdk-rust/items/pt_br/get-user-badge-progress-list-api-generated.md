## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| user_id | String | Não |  |
| limit | f64 | Não |  |
| skip | f64 | Não |  |

## Resposta

Retorna: [`ApiGetUserBadgeProgressListResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_progress_list_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_user_badge_progress_list'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetUserBadgeProgressListParams {
    tenant_id: "acme-corp-tenant".to_string(),
    user_id: Some("user-8f3a2b7c".to_string()),
    limit: Some(25.0),
    skip: Some(0.0),
};

let response = get_user_badge_progress_list(&configuration, params).await?;

if let Some(badge_progress) = &response.badges {
    for badge in badge_progress {
        println!("Badge: {} - Progresso: {}/{}", badge.badge_id, badge.current_count, badge.required_count);
    }
}
[inline-code-end]