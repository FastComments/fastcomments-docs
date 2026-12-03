Kiracının (tenant) için yapılandırılmış webhooks'ları, hem dashboard tarafından yönetilen satırlar hem de API abonelikleri olmak üzere listeler.

## Parametreler

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| event | models::WebhookEventName | No |  |
| domain | String | No |  |
| source | models::WebhookSource | No |  |
| skip | f64 | No |  |

## Yanıt

Döndürür: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhooks_response.rs)

## Örnek

[inline-code-attrs-start title = 'get_webhooks Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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