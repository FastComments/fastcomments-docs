Zabeležite glas na anketi ili premestite postojeći glas na drugu opciju. Glasač ima najviše jedan glas po
anketi, tako da ponovno pozivanje za istog glasača premešta njegov glas umesto da dodaje novi.

Ovo poštuje podešavanja ankete sajta: ako je glasanje ograničeno samo na prijavljene korisnike, glas sa samo
anonUserId se odbija, a anonimni glasovi su ograničeni brojačem po IP adresi po anketi.

## Parametri

| Ime | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |

## Odgovor

Vraća: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_poll_vote_response.go)

## Primer

[inline-code-attrs-start title = 'CreatePollVote primer'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	createPollVoteBody := *openapiclient.NewCreatePollVoteBody("CommentId_example", "OptionId_example") // CreatePollVoteBody | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.CreatePollVote(context.Background()).TenantId(tenantId).CreatePollVoteBody(createPollVoteBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.CreatePollVote``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePollVote`: CreatePollVoteResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.CreatePollVote`: %v\n", resp)
}
[inline-code-end]