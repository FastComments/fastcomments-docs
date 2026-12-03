## Parametri

| Nome | Tipo | Richiesto | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| user_id | String | No |  |
| limit | f64 | No |  |
| skip | f64 | No |  |

## Risposta

Restituisce: [`ApiGetUserBadgeProgressListResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_progress_list_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_user_badge_progress_list'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
        println!("Badge: {} - Progress: {}/{}", badge.badge_id, badge.current_count, badge.required_count);
    }
}
[inline-code-end]