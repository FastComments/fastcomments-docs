Абонира URL към събитие за коментар (REST hook subscribe). Повторното абониране на същия URL за същото
събитие и домейн връща съществуващия абонамент. Доставките са подписани с HMAC, вижте ръководството за
webhooks; legacy `token` хедърът никога не се изпраща към API абонаменти.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| create_webhook_params | models::CreateWebhookParams | Да |  |

## Отговор

Връща: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_webhook_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за create_webhook'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let webhook_params = models::CreateWebhookParams {
    name: Some("Comment Notifications".to_string()),
    event_name: WebhookEventName::CommentCreated,
    http_method: Some(WebhookHttpMethod::Post),
    url: "https://api.acme-corp.com/hooks/fastcomments".to_string(),
    source: Some(WebhookSource::UserCreated),
    ..Default::default()
};

let params = CreateWebhookParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_webhook_params: webhook_params,
};

let response: CreateWebhookResponse = create_webhook(&configuration, params).await?;

if response.status == ApiStatus::Success {
    if let Some(webhook) = response.webhook {
        println!("Created webhook {} -> {}", webhook.id, webhook.url);
    }
}
[inline-code-end]