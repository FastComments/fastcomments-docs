Подписывает URL на событие комментария (REST hook subscribe). Повторная подписка того же URL на то же
событие и домен возвращает существующую подписку. Доставки подписаны HMAC, см. руководство по вебхукам; устаревший заголовок `token` никогда не отправляется в API-подписки.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| create_webhook_params | models::CreateWebhookParams | Да |  |

## Ответ

Возвращает: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_webhook_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример create_webhook'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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