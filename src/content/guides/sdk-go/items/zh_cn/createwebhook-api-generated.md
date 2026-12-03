将一个 URL 订阅到评论事件（REST hook 订阅）。再次将相同的 URL 订阅到相同的事件和域名会返回现有的订阅。交付内容经过 HMAC 签名，请参阅 webhooks 指南；旧版 `token` 请求头永远不会发送到 API 订阅。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |

## 响应

返回：[`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_webhook_response.go)

## 示例

[inline-code-attrs-start title = 'CreateWebhook 示例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | 
	createWebhookParams := *openapiclient.NewCreateWebhookParams("Url_example", openapiclient.WebhookEventName("comment-created")) // CreateWebhookParams | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.CreateWebhook(context.Background()).TenantId(tenantId).CreateWebhookParams(createWebhookParams).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "调用 `DefaultAPI.CreateWebhook` 时出错: %v\n", err)
		fmt.Fprintf(os.Stderr, "完整 HTTP 响应: %v\n", r)
	}
	// 来自 `CreateWebhook` 的响应: CreateWebhookResponse
	fmt.Fprintf(os.Stdout, "来自 `DefaultAPI.CreateWebhook` 的响应: %v\n", resp)
}
[inline-code-end]