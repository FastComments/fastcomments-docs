Ustvari nov preizkusni račun za AI agenta brez človeške prijave. Za klic tega ni potreben API ključ.

Odgovor vsebuje ID najemnika (tenant id), API ključ, ki takoj deluje proti REST API in
MCP strežniku, ter URL za prevzem računa. URL za prevzem posredujte človeku, za katerega delate: njegovo odpiranje, medtem ko
ste prijavljeni v FastComments, pripne račun k njemu. Neprevzeti računi in njihovi ključi
so izbrisani 72 ur po ustvarjanju. Do prevzema ima račun standardne omejitve preizkusnega obdobja.

## Odgovor

Vrne: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Primer

[inline-code-attrs-start title = 'Primer CreateAgentTenant'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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