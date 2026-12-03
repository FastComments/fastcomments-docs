Identifikerer den brugte legitimationsoplysning: den tenant, den tilhører, og for OAuth-tokens den bruger, der godkendte den.
Integrationer bruger dette til at teste en forbindelse og mærke den.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Svar

Returnerer: [`GetMeResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_me_response.go)

## Eksempel

[inline-code-attrs-start title = 'GetMe Eksempel'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetMe(context.Background()).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetMe``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMe`: GetMeResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetMe`: %v\n", resp)
}
[inline-code-end]