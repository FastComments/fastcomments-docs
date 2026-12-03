Naroči URL na dogodek komentarja (REST hook subscribe). Ponovna naročnina istega URL-ja na isti
dogodek in domeno vrne obstoječo naročnino. Dostave so podpisane s HMAC, glejte vodnik za
webhooks; zastarela glava `token` nikoli ni poslana naročninam API-ja.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| create_webhook_params | models::CreateWebhookParams | Da |  |

## Odgovor

Vrne: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_webhook_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer create_webhook'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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