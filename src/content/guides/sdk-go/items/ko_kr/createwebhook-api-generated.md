URL을 댓글 이벤트(REST hook subscribe)에 구독합니다. 동일한 URL을 동일한 이벤트와 도메인에 다시 구독하면 기존 구독이 반환됩니다. 전달 내용은 HMAC으로 서명되며, 자세한 내용은 webhooks 가이드를 참조하세요. 레거시 `token` 헤더는 API 구독에는 절대 전송되지 않습니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |

## 응답

반환값: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_webhook_response.go)

## 예제

[inline-code-attrs-start title = 'CreateWebhook 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.CreateWebhook``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateWebhook`: CreateWebhookResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.CreateWebhook`: %v\n", resp)
}
[inline-code-end]