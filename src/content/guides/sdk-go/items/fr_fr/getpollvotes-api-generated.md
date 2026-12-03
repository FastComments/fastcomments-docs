Les votes individuels derrière les totaux d'un sondage, du plus ancien au plus récent.

Un sondage appartient à un commentaire, donc les votes sont toujours lus un sondage à la fois - commentId est requis. Cela
garantit que chaque requête utilise les index que la collection possède déjà.

Respecte la confidentialité du sondage : les votes d'un sondage anonyme ne peuvent pas être lus (poll-anonymous), ni ici ni par id.

## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui |  |
| commentId | string | query | Oui |  |
| voterId | string | query | Non |  |
| optionId | string | query | Non |  |
| skip | integer | query | Non |  |

## Réponse

Retourne : [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_votes_response.go)

## Exemple

[inline-code-attrs-start title = 'Exemple GetPollVotes'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	voterId := "voterId_example" // string |  (optional)
	optionId := "optionId_example" // string |  (optional)
	skip := int32(56) // int32 |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetPollVotes(context.Background()).TenantId(tenantId).CommentId(commentId).VoterId(voterId).OptionId(optionId).Skip(skip).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetPollVotes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPollVotes`: GetPollVotesResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetPollVotes`: %v\n", resp)
}
[inline-code-end]