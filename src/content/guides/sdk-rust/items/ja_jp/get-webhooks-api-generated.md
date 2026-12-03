テナントに設定されたウェブフックの一覧を返します。ダッシュボードで管理されている行とAPIサブスクリプションの両方が含まれます。

## パラメーター

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| event | models::WebhookEventName | いいえ |  |
| domain | String | いいえ |  |
| source | models::WebhookSource | いいえ |  |
| skip | f64 | いいえ |  |

## レスポンス

戻り値: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhooks_response.rs)

## 例

[inline-code-attrs-start title = 'get_webhooks の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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