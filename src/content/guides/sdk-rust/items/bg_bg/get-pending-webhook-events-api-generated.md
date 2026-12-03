## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| comment_id | String | Не |  |
| external_id | String | Не |  |
| event_type | String | Не |  |
| domain | String | Не |  |
| attempt_count_gt | f64 | Не |  |
| skip | f64 | Не |  |

## Отговор

Връща: [`GetPendingWebhookEventsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_pending_webhook_events_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за get_pending_webhook_events'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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