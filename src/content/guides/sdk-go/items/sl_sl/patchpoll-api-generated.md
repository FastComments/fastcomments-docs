Uredite anketo na mestu, pri čemer ohranite njene rezultate: spremenite vprašanje, preimenujte možnost, jo zaprite ali ponovno odprite,
ali spremenite, kdo lahko vidi volivce. Možnosti so naslovljene z id - za dodajanje, odstranjevanje ali prerazporeditev jih pošljite s PUT kot celoten seznam.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |

## Odgovor

Vrne: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## Primer

[inline-code-attrs-start title = 'Primer PatchPoll'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	commentPollPatch := *openapiclient.NewCommentPollPatch() // CommentPollPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.PatchPoll(context.Background(), commentId).TenantId(tenantId).CommentPollPatch(commentPollPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Napaka pri klicu `DefaultAPI.PatchPoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Poln HTTP odgovor: %v\n", r)
	}
	// response from `PatchPoll`: SavePollResponse
	fmt.Fprintf(os.Stdout, "Odgovor od `DefaultAPI.PatchPoll`: %v\n", resp)
}
[inline-code-end]