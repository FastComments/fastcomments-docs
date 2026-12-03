## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| commentId | string | path | Ja |  |
| urlId | string | query | Nee |  |
| broadcastId | string | query | Nee |  |
| sso | string | query | Nee |  |

## Response

Geeft terug: [`VotePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_vote_poll_response.go)

## Voorbeeld

[inline-code-attrs-start title = 'VotePoll Voorbeeld'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	votePollBody := *openapiclient.NewVotePollBody("OptionId_example") // VotePollBody | 
	urlId := "urlId_example" // string |  (optioneel)
	broadcastId := "broadcastId_example" // string |  (optioneel)
	sso := "sso_example" // string |  (optioneel)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.VotePoll(context.Background(), tenantId, commentId).VotePollBody(votePollBody).UrlId(urlId).BroadcastId(broadcastId).Sso(sso).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.VotePoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `VotePoll`: VotePollResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.VotePoll`: %v\n", resp)
}
[inline-code-end]