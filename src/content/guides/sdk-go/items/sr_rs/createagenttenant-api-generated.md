Креира нови пробни налог за AI агента без људске регистрације. За позив овога није потребан API кључ.

Одговор садржи ID станара (tenant id), API кључ који одмах ради са REST API-јем и MCP сервером, и URL за преузимање налога (claim URL). Дајте claim URL особи за коју радите: отварање исте док је пријављен на FastComments везује налог за њу. Непреузети налози, као и њихови кључеви, бришу се 72 сата након креирања. Док се не преузме, налог има стандардна пробна ограничења.

## Одговор

Враћа: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Пример

[inline-code-attrs-start title = 'CreateAgentTenant пример'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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