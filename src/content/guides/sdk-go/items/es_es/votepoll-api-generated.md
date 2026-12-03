## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sí |  |
| commentId | string | path | Sí |  |
| urlId | string | query | No |  |
| broadcastId | string | query | No |  |
| sso | string | query | No |  |

## Respuesta

Devuelve: [`VotePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_vote_poll_response.go)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de VotePoll'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	urlId := "urlId_example" // string |  (opcional)
	broadcastId := "broadcastId_example" // string |  (opcional)
	sso := "sso_example" // string |  (opcional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.VotePoll(context.Background(), tenantId, commentId).VotePollBody(votePollBody).UrlId(urlId).BroadcastId(broadcastId).Sso(sso).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.VotePoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// respuesta de `VotePoll`: VotePollResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.VotePoll`: %v\n", resp)
}
[inline-code-end]