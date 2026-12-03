Allega un sondaggio a un commento, oppure imposta lo stato completo del sondaggio che possiede già.

Le opzioni vengono abbinate tramite id: un'opzione inviata con l'id di un'opzione esistente mantiene i suoi voti (e assume la
nuova etichetta e posizione), un'opzione inviata senza id viene aggiunta, e le opzioni esistenti omesse dall'elenco
vengono rimosse insieme ai voti espressi su di esse.

Non mantenere nessun id di opzione esistente su un sondaggio che ha voti li elimina tutti, quindi è necessario replaceVotes=true.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| commentId | string | path | Sì |  |
| replaceVotes | boolean | query | No |  |

## Risposta

Restituisce: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## Esempio

[inline-code-attrs-start title = 'Esempio di PutPoll'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	replaceVotes := true // bool |  (opzionale)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.PutPoll(context.Background(), commentId).TenantId(tenantId).CommentPollPutInput(commentPollPutInput).ReplaceVotes(replaceVotes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Errore durante la chiamata a `DefaultAPI.PutPoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Risposta HTTP completa: %v\n", r)
	}
	// risposta da `PutPoll`: SavePollResponse
	fmt.Fprintf(os.Stdout, "Risposta da `DefaultAPI.PutPoll`: %v\n", resp)
}
[inline-code-end]