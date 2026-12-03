Listet die für den Tenant konfigurierten Webhooks auf, sowohl dashboard-verwaltete Einträge als auch API-Abonnements.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| event | string | query | Nein |  |
| domain | string | query | Nein |  |
| source | string | query | Nein |  |
| skip | number | query | Nein |  |

## Antwort

Gibt zurück: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_webhooks_response.go)

## Beispiel

[inline-code-attrs-start title = 'GetWebhooks Beispiel'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	domain := "domain_example" // string |  (optional)
	source := openapiclient.WebhookSource("dashboard") // WebhookSource |  (optional)
	skip := float64(1.2) // float64 |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetWebhooks(context.Background()).TenantId(tenantId).Event(event).Domain(domain).Source(source).Skip(skip).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetWebhooks``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWebhooks`: GetWebhooksResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetWebhooks`: %v\n", resp)
}
[inline-code-end]