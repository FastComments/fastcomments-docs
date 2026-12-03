Cria uma nova conta de teste para um agente de IA sem cadastro humano. Não é necessária uma chave de API para chamar este endpoint.

A resposta contém o id do tenant, uma chave de API que funciona imediatamente contra a REST API e o servidor MCP, e uma URL de reivindicação (claim URL). Entregue a URL de reivindicação à pessoa para quem você está trabalhando: ao abri-la enquanto está logada no FastComments, a conta é vinculada a ela. Contas não reivindicadas, e suas chaves, são excluídas 72 horas após a criação. Até ser reivindicada, a conta possui os limites padrão de teste.

## Resposta

Retorna: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de CreateAgentTenant'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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