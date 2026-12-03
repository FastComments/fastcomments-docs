为 AI 代理创建一个新的试用账户，无需人工注册。调用此接口无需 API 密钥。

响应中包含租户 ID、一个可立即用于 REST API 和 MCP 服务器的 API 密钥，以及一个认领 URL。请将认领 URL 提供给您所服务的人工用户：在登录 FastComments 的状态下打开该链接，即可将账户绑定到该用户。未认领的账户及其密钥将在创建 72 小时后被删除。在认领之前，账户受标准试用限制约束。

## 响应

返回：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## 示例

[inline-code-attrs-start title = 'CreateAgentTenant 示例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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