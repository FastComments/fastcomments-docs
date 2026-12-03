Webhook teslimatlarının kullandığı tam biçimde son yorumlar; entegrasyonlar oluşturmak için (örneğin Zapier
örnek verisi). Her olay aynı yorum nesnesini teslim eder, bu yüzden `event` yalnızca geçerli olmak zorundadır.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| event | string | query | Hayır |  |
| limit | number | query | Hayır |  |

## Yanıt

Döndürür: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_webhook_sample_payloads_response.go)

## Örnek

[inline-code-attrs-start title = 'GetWebhookSamplePayloads Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	event := openapiclient.WebhookEventName("comment-created") // WebhookEventName |  (optional)
	limit := float64(1.2) // float64 |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetWebhookSamplePayloads(context.Background()).TenantId(tenantId).Event(event).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetWebhookSamplePayloads``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWebhookSamplePayloads`: GetWebhookSamplePayloadsResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetWebhookSamplePayloads`: %v\n", resp)
}
[inline-code-end]