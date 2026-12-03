תגובות אחרונות בדיוק בצורה שבה משתמשות משלוחי webhook, לצורך בניית אינטגרציות (לדוגמה נתוני דוגמה של Zapier). כל אירוע מספק את אותו אובייקט תגובה, ולכן `event` רק צריך להיות תקף.

## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| event | string | query | לא |  |
| limit | number | query | לא |  |

## תשובה

מחזיר: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_webhook_sample_payloads_response.go)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-GetWebhookSamplePayloads'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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