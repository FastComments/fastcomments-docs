列出為租戶設定的 webhooks,包括儀表板管理的資料列與 API 訂閱。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| event | models::WebhookEventName | 否 |  |
| domain | String | 否 |  |
| source | models::WebhookSource | 否 |  |
| skip | f64 | 否 |  |

## 回應

回傳:[`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhooks_response.rs)

## 範例

[inline-code-attrs-start title = 'get_webhooks 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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