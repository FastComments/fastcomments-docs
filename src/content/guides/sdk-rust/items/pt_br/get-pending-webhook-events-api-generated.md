## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| comment_id | String | Não |  |
| external_id | String | Não |  |
| event_type | String | Não |  |
| domain | String | Não |  |
| attempt_count_gt | f64 | Não |  |
| skip | f64 | Não |  |

## Resposta

Retorna: [`GetPendingWebhookEventsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_pending_webhook_events_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_pending_webhook_events'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPendingWebhookEventsParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: Some("comment-9f8e7d6c".to_string()),
    external_id: Some("user-12345".to_string()),
    event_type: Some("comment.created".to_string()),
    domain: Some("https://news.example.com".to_string()),
    attempt_count_gt: Some(2.0),
    skip: Some(0.0),
};

let response = get_pending_webhook_events(&configuration, params).await?;

for event in response.events.iter() {
    println!("Pending event: {} (attempts: {})", event.id, event.attempt_count);
}
[inline-code-end]