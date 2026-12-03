Изброява уебхоуковете, конфигурирани за наемателя (tenant), както редовете, управлявани от таблото, така и API абонаментите.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| event | models::WebhookEventName | Не |  |
| domain | String | Не |  |
| source | models::WebhookSource | Не |  |
| skip | f64 | Не |  |

## Отговор

Връща: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhooks_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за get_webhooks'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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