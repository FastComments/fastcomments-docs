Erstellt ein neues Testkonto für einen KI-Agenten ohne menschliche Registrierung. Für den Aufruf wird kein API-Schlüssel benötigt.

Die Antwort enthält die Tenant-ID, einen API-Schlüssel, der sofort gegen die REST-API und den MCP-Server funktioniert, sowie eine Claim-URL. Übergeben Sie die Claim-URL an den Menschen, für den Sie arbeiten: Wenn sie beim Öffnen bei FastComments angemeldet sind, wird das Konto ihnen zugeordnet. Nicht beanspruchte Konten und ihre Schlüssel werden 72 Stunden nach der Erstellung gelöscht. Bis zur Beanspruchung gelten die Standard-Testlimits für das Konto.

## Antwort

Gibt zurück: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Beispiel

[inline-code-attrs-start title = 'CreateAgentTenant Beispiel'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	createAgentTenantBody := *openapiclient.NewCreateAgentTenantBody() // CreateAgentTenantBody | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.CreateAgentTenant(context.Background()).CreateAgentTenantBody(createAgentTenantBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.CreateAgentTenant``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAgentTenant`: CreateAgentTenantResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.CreateAgentTenant`: %v\n", resp)
}
[inline-code-end]