列出为租户配置的 webhooks，包括仪表板管理的条目和 API 订阅。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| event | models::WebhookEventName | 否 |  |
| domain | String | 否 |  |
| source | models::WebhookSource | 否 |  |
| skip | f64 | 否 |  |

## 响应

返回：[`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhooks_response.rs)

## 示例

[inline-code-attrs-start title = 'get_webhooks 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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