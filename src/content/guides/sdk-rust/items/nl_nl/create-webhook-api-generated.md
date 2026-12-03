Abonneert een URL op een comment-gebeurtenis (REST hook subscribe). Als dezelfde URL opnieuw wordt geabonneerd op dezelfde gebeurtenis en hetzelfde domein, wordt de bestaande abonnement geretourneerd. Leveringen zijn ondertekend met HMAC, zie de webhooks-gids; de verouderde `token`-header wordt nooit verzonden naar API-abonnementen.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| create_webhook_params | models::CreateWebhookParams | Ja |  |

## Response

Retourneert: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_webhook_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'create_webhook Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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