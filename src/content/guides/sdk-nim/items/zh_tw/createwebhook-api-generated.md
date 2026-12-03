將 URL 訂閱至評論事件(REST hook 訂閱)。再次將相同的 URL 訂閱至相同的事件與網域時,會回傳現有的訂閱。傳送內容會以 HMAC 簽署,請參閱 webhooks 指南;舊版的 `token` 標頭永遠不會傳送至 API 訂閱。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createWebhookParams | CreateWebhookParams | 否 |  |

## 回應

回傳:[`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## 範例

[inline-code-attrs-start title = 'createWebhook 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (webhookResponse, httpResponse) = client.createWebhook(
  tenantId = "my-tenant-123",
  createWebhookParams = CreateWebhookParams(
    url = "https://example.com/hooks/fastcomments",
    events = @["comment.created", "comment.approved"],
    isActive = true
  )
)

if webhookResponse.isSome:
  echo "Webhook created successfully"
else:
  echo "Webhook creation failed"
[inline-code-end]