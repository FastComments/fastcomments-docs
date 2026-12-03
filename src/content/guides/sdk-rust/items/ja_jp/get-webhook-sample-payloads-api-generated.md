Webhook配信と全く同じ形式の最近のコメント。統合の構築(例えばZapierのサンプルデータ)に使用します。すべてのイベントが同じコメントオブジェクトを配信するため、`event` は有効な値である必要があるだけです。

## パラメーター

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| event | models::WebhookEventName | いいえ |  |
| limit | f64 | いいえ |  |

## レスポンス

戻り値: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhook_sample_payloads_response.rs)

## 例

[inline-code-attrs-start title = 'get_webhook_sample_payloads の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_webhook_sample_payloads(
    configuration: &configuration::Configuration,
) -> Result<GetWebhookSamplePayloadsResponse, Error> {
    let params = GetWebhookSamplePayloadsParams {
        tenant_id: "acme-corp-tenant".to_string(),
        event: Some(models::WebhookEventName::CommentCreated),
        limit: Some(10.0),
    };

    let response = get_webhook_sample_payloads(configuration, params).await?;
    println!("Fetched {} sample payloads", response.status);

    Ok(response)
}
[inline-code-end]