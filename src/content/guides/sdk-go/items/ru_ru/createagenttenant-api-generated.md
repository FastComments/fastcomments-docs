Создает новую пробную учетную запись для ИИ-агента без участия человека. Для вызова этого метода API-ключ не требуется.

Ответ содержит идентификатор tenant, API-ключ, который сразу работает с REST API и MCP-сервером, а также URL для привязки (claim URL). Передайте claim URL человеку, для которого вы работаете: открыв его, будучи авторизованным в FastComments, он привяжет учетную запись к нему. Непривязанные учетные записи и их ключи удаляются через 72 часа после создания. До привязки на учетную запись действуют стандартные ограничения пробного периода.

## Ответ

Возвращает: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Пример

[inline-code-attrs-start title = 'Пример CreateAgentTenant'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	// ответ от `CreateAgentTenant`: CreateAgentTenantResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.CreateAgentTenant`: %v\n", resp)
}
[inline-code-end]