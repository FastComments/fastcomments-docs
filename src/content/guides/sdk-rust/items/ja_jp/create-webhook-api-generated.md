URLをコメントイベントにサブスクライブします(REST hook subscribe)。同じURLを同じイベントとドメインに再度サブスクライブした場合、既存のサブスクリプションが返されます。配信はHMACで署名されます。詳細はwebhooksガイドを参照してください。レガシーな `token` ヘッダーはAPIサブスクリプションには送信されません。

## パラメーター

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| create_webhook_params | models::CreateWebhookParams | はい |  |

## レスポンス

戻り値: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_webhook_response.rs)

## 例

[inline-code-attrs-start title = 'create_webhook の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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