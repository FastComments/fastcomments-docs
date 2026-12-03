## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | path | Oui |  |
| commentId | string | path | Oui |  |
| urlId | string | query | Non |  |
| broadcastId | string | query | Non |  |
| sso | string | query | Non |  |

## Réponse

Retourne : [`VotePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_vote_poll_response.go)

## Exemple

[inline-code-attrs-start title = 'Exemple VotePoll'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	urlId := "urlId_example" // string |  (optional)
	broadcastId := "broadcastId_example" // string |  (optional)
	sso := "sso_example" // string |  (optional)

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