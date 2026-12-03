İnsan kaydı olmadan bir AI ajanı için yeni bir deneme hesabı oluşturur. Bu çağrı için API anahtarı gerekmez.

Yanıt, tenant kimliğini, REST API ve MCP sunucusuna karşı hemen çalışabilen bir API anahtarını ve bir claim URL'si içerir. Claim URL'sini çalıştığınız kişiye verin: FastComments'a giriş yapmışken açıldığında hesabı ona bağlar. Talep edilmemiş (unclaimed) hesaplar ve anahtarları, oluşturulduktan 72 saat sonra silinir. Talep edilene kadar hesap standart deneme sınırlarına sahiptir.

## Yanıt

Döndürür: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_agent_tenant_response.go)

## Örnek

[inline-code-attrs-start title = 'CreateAgentTenant Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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