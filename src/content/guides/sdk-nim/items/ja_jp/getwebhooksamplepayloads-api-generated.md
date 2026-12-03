Webhook配信とまったく同じ形式の最近のコメント。統合を構築するためのサンプルデータ(例: Zapierのサンプルデータ)として使用できます。すべてのイベントは同じコメントオブジェクトを配信するため、`event`は有効であるだけで構いません。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| options | GetWebhookSamplePayloadsOptions | いいえ |  |

## レスポンス

戻り値: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## 例

[inline-code-attrs-start title = 'getWebhookSamplePayloadsの例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getWebhookSamplePayloads(
  tenantId = "my-tenant-123",
  options = GetWebhookSamplePayloadsOptions()
)

if response.isSome:
  let samplePayloads = response.get()
  echo "Sample payloads retrieved successfully"
  echo samplePayloads
else:
  echo "Failed to retrieve sample payloads"
  echo httpResponse.status
[inline-code-end]