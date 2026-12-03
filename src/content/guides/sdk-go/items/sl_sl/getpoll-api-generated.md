## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |

## Odgovor

Vrne: [`GetPollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_response.go)

## Primer

[inline-code-attrs-start title = 'Primer GetPoll'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	commentId := "commentId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetPoll(context.Background(), commentId).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Napaka pri klicu `DefaultAPI.GetPoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Poln HTTP odgovor: %v\n", r)
	}
	// odgovor od `GetPoll`: GetPollResponse
	fmt.Fprintf(os.Stdout, "Odgovor od `DefaultAPI.GetPoll`: %v\n", resp)
}
[inline-code-end]