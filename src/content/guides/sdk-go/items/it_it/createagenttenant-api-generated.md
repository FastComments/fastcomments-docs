Crea un nuovo account di prova per un agente AI senza registrazione umana. Non è necessaria alcuna API key per chiamare questo endpoint.

La risposta contiene il tenant id, una API key che funziona immediatamente sia con la REST API che con il server MCP, e un claim URL. Fornisci il claim URL alla persona per cui stai lavorando: aprendolo mentre è connessa a FastComments, l'account verrà associato a lei. Gli account non rivendicati, insieme alle loro chiavi, vengono eliminati 72 ore dopo la creazione. Finché non viene rivendicato, l'account ha i limiti standard della prova.

## Response

Returns: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Example

[inline-code-attrs-start title = 'Esempio di CreateAgentTenant'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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