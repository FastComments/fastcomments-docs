## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| id | string | path | Da |  |

## Odgovor

Vrne: [`GetPollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_vote_response.go)

## Primer

[inline-code-attrs-start title = 'Primer GetPollVote'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	id := "id_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetPollVote(context.Background(), id).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Napaka pri klicu `DefaultAPI.GetPollVote``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Celoten odgovor HTTP: %v\n", r)
	}
	// odgovor od `GetPollVote`: GetPollVoteResponse
	fmt.Fprintf(os.Stdout, "Odgovor od `DefaultAPI.GetPollVote`: %v\n", resp)
}
[inline-code-end]