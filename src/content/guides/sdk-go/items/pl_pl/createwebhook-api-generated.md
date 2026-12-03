Subskrybuje URL do zdarzenia komentarza (REST hook subscribe). Ponowna subskrypcja tego samego URL do tego samego
zdarzenia i domeny zwraca istniejącą subskrypcję. Dostarczenia są podpisywane HMAC, zobacz przewodnik
webhooks; starszy nagłówek `token` nigdy nie jest wysyłany do subskrypcji API.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |

## Odpowiedź

Zwraca: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_webhook_response.go)

## Przykład

[inline-code-attrs-start title = 'Przykład CreateWebhook'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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