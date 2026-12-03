מפרט את ה-webhooks המוגדרים עבור ה-tenant, הן שורות המנוהלות דרך הדשבורד והן מנויי API.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenant_id | String | כן |  |
| event | models::WebhookEventName | לא |  |
| domain | String | לא |  |
| source | models::WebhookSource | לא |  |
| skip | f64 | לא |  |

## תגובה

מחזיר: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhooks_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-get_webhooks'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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