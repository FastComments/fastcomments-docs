Subskrybuje URL do zdarzenia komentarza (REST hook subscribe). Ponowna subskrypcja tego samego URL dla tego samego
zdarzenia i domeny zwraca istniejącą subskrypcję. Dostarczenia są podpisywane HMAC, zobacz przewodnik
webhooks; starszy nagłówek `token` nigdy nie jest wysyłany do subskrypcji API.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| create_webhook_params | models::CreateWebhookParams | Tak |  |

## Odpowiedź

Zwraca: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_webhook_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład create_webhook'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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