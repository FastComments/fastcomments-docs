Modifica un sondaggio sul posto, mantenendo i suoi conteggi: cambia la domanda, rinomina un'opzione, chiudi o riapri il sondaggio,
o cambia chi può vedere gli elettori. Le opzioni sono identificate tramite id - per aggiungerle, rimuoverle o riordinarle, esegui una PUT dell'intero elenco.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| commentId | string | path | Sì |  |

## Risposta

Restituisce: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## Esempio

[inline-code-attrs-start title = 'Esempio di PatchPoll'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
		fmt.Fprintf(os.Stderr, "Errore durante la chiamata a `DefaultAPI.PatchPoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Risposta HTTP completa: %v\n", r)
	}
	// risposta da `PatchPoll`: SavePollResponse
	fmt.Fprintf(os.Stdout, "Risposta da `DefaultAPI.PatchPoll`: %v\n", resp)
}
[inline-code-end]