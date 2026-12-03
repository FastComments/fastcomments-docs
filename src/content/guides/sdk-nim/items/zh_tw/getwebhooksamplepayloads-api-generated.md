最近留言的範例資料，格式與 webhook 傳遞內容完全一致，適合用於建置整合(例如 Zapier 的範例資料)。每個事件都傳遞相同的留言物件，因此 `event` 只需為有效值即可。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| options | GetWebhookSamplePayloadsOptions | 否 |  |

## 回應

回傳:[`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## 範例

[inline-code-attrs-start title = 'getWebhookSamplePayloads 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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