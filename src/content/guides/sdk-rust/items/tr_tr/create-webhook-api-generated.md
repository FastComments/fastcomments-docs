Bir URL'yi bir yorum olayına abone eder (REST hook subscribe). Aynı URL'yi aynı olay ve alan adına (domain) tekrar abone etmek, mevcut aboneliği döndürür. Teslimatlar HMAC ile imzalanır, bkz. webhooks rehberi; eski `token` başlığı API aboneliklerine asla gönderilmez.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| create_webhook_params | models::CreateWebhookParams | Evet |  |

## Yanıt

Döndürür: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_webhook_response.rs)

## Örnek

[inline-code-attrs-start title = 'create_webhook Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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