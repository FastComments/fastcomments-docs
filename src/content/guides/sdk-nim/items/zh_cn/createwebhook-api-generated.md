将一个 URL 订阅到评论事件（REST hook 订阅）。再次将相同的 URL 订阅到相同的事件和域名会返回现有的订阅。交付内容使用 HMAC 签名，请参阅 webhooks 指南；旧版 `token` 头部绝不会发送到 API 订阅。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createWebhookParams | CreateWebhookParams | 否 |  |

## 响应

返回：[`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## 示例

[inline-code-attrs-start title = 'createWebhook 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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