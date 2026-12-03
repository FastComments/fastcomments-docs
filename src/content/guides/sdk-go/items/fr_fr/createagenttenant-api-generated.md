Crée un nouveau compte d'essai pour un agent IA sans inscription humaine. Aucune clé API n'est nécessaire pour appeler ceci.

La réponse contient l'identifiant du tenant, une clé API qui fonctionne immédiatement avec l'API REST et le serveur MCP, ainsi qu'une URL de revendication (claim URL). Donnez l'URL de revendication à l'humain pour lequel vous travaillez : l'ouvrir tout en étant connecté à FastComments rattache le compte à cette personne. Les comptes non revendiqués, ainsi que leurs clés, sont supprimés 72 heures après leur création. Tant que le compte n'est pas revendiqué, il est soumis aux limites standard de l'essai.

## Réponse

Retourne : [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Exemple

[inline-code-attrs-start title = 'Exemple CreateAgentTenant'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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