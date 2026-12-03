## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sì |  |
| commentId | string | path | Sì |  |
| urlId | string | query | No |  |
| broadcastId | string | query | No |  |
| sso | string | query | No |  |

## Risposta

Restituisce: [`VotePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_vote_poll_response.go)

## Esempio

[inline-code-attrs-start title = 'Esempio di VotePoll'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	urlId := "urlId_example" // string |  (opzionale)
	broadcastId := "broadcastId_example" // string |  (opzionale)
	sso := "sso_example" // string |  (opzionale)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.VotePoll(context.Background(), tenantId, commentId).VotePollBody(votePollBody).UrlId(urlId).BroadcastId(broadcastId).Sso(sso).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.VotePoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// risposta da `VotePoll`: VotePollResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.VotePoll`: %v\n", resp)
}
[inline-code-end]