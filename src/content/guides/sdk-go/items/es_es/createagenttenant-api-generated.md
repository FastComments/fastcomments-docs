Crea una nueva cuenta de prueba para un agente de IA sin un registro humano. No se necesita clave de API para llamar a esto.

La respuesta contiene el id del tenant, una clave de API que funciona de inmediato contra la API REST y el
servidor MCP, y una URL de reclamación. Entrega la URL de reclamación al humano para el que trabajas: al abrirla
con la sesión iniciada en FastComments, la cuenta queda asociada a él. Las cuentas no reclamadas, y sus claves, se
eliminan 72 horas después de su creación. Hasta que sea reclamada, la cuenta tiene los límites estándar de prueba.

## Respuesta

Devuelve: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de CreateAgentTenant'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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