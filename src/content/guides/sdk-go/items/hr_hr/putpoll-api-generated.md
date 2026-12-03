Priložite anketu uz komentar ili postavite cijelo stanje ankete koju već ima.

Opcije se usklađuju po id: opcija poslana s id-om postojeće opcije zadržava svoje glasove (i preuzima novu
oznaku i poziciju), opcija poslana bez id-a dodaje se, a postojeće opcije izostavljene s popisa uklanjaju se
zajedno s glasovima danima na njima.

Ako na anketi koja ima glasove ne zadržite nijedan postojeći id opcije, svi se brišu, pa je za to potrebno replaceVotes=true.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |
| replaceVotes | boolean | query | Ne |  |

## Odgovor

Vraća: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## Primjer

[inline-code-attrs-start title = 'PutPoll primjer'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	commentPollPutInput := *openapiclient.NewCommentPollPutInput("Question_example", []openapiclient.CommentPollOptionInput{*openapiclient.NewCommentPollOptionInput("Label_example")}) // CommentPollPutInput | 
	replaceVotes := true // bool |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.PutPoll(context.Background(), commentId).TenantId(tenantId).CommentPollPutInput(commentPollPutInput).ReplaceVotes(replaceVotes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.PutPoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PutPoll`: SavePollResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.PutPoll`: %v\n", resp)
}
[inline-code-end]