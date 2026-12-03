Wyświetla listę webhooków skonfigurowanych dla tenanta, obejmując zarówno wiersze zarządzane z pulpitu, jak i subskrypcje API.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| event | models::WebhookEventName | Nie |  |
| domain | String | Nie |  |
| source | models::WebhookSource | Nie |  |
| skip | f64 | Nie |  |

## Odpowiedź

Zwraca: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhooks_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład get_webhooks'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetWebhooksParams {
    tenant_id: String::from("acme-corp-tenant"),
    event: Some(models::WebhookEventName::CommentCreated),
    domain: Some(String::from("news.example.com")),
    source: Some(models::WebhookSource::Api),
    skip: Some(0.0),
};

let webhooks_response = get_webhooks(&configuration, params).await?;

for webhook in webhooks_response.webhooks {
    println!("Webhook: {} -> {}", webhook.id, webhook.url);
}
[inline-code-end]