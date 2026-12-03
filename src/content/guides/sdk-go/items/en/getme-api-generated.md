Identifies the credential in use: the tenant it belongs to and, for OAuth tokens, the user who authorized it.
Integrations use this to test a connection and label it.

## Parameters

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |

## Response

Returns: [`GetMeResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_me_response.go)

## Example

[inline-code-attrs-start title = 'GetMe Example'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
