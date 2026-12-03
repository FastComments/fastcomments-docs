Създава нов пробен акаунт за AI агент без човешка регистрация. Не е необходим API ключ за извикване на това.

Отговорът съдържа tenant id, API ключ, който работи веднага срещу REST API-то и MCP сървъра, и claim URL. Дайте claim URL-а на човека, за когото работите: отварянето му, докато сте влезли в FastComments, прикачва акаунта към него. Непотърсени акаунти и техните ключове се изтриват 72 часа след създаването. До потърсването акаунтът има стандартните пробни ограничения.

## Отговор

Връща: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Пример

[inline-code-attrs-start title = 'Пример за CreateAgentTenant'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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