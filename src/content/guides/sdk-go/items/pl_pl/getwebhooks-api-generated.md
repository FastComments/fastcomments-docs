Wyświetla listę webhooków skonfigurowanych dla tenanta, zarówno wierszy zarządzanych z dashboardu, jak i subskrypcji API.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| event | string | query | Nie |  |
| domain | string | query | Nie |  |
| source | string | query | Nie |  |
| skip | number | query | Nie |  |

## Odpowiedź

Zwraca: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_webhooks_response.go)

## Przykład

[inline-code-attrs-start title = 'Przykład GetWebhooks'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	event := openapiclient.WebhookEventName("comment-created") // WebhookEventName |  (opcjonalnie)
	domain := "domain_example" // string |  (opcjonalnie)
	source := openapiclient.WebhookSource("dashboard") // WebhookSource |  (opcjonalnie)
	skip := float64(1.2) // float64 |  (opcjonalnie)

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