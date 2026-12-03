Navodi vebhukove konfigurisane za zakupca, uključujući i redove upravljane preko kontrolne table i API pretplate.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| event | string | query | Ne |  |
| domain | string | query | Ne |  |
| source | string | query | Ne |  |
| skip | number | query | Ne |  |

## Odgovor

Vraća: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_webhooks_response.go)

## Primer

[inline-code-attrs-start title = 'GetWebhooks primer'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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