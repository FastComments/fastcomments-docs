Retrair um voto. A opção em que ele foi dado devolve sua contagem.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| id | string | path | Sim |  |

## Resposta

Retorna: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_delete_poll_vote_response.go)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de DeletePollVote'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	id := "id_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.DeletePollVote(context.Background(), id).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.DeletePollVote``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// resposta de `DeletePollVote`: DeletePollVoteResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.DeletePollVote`: %v\n", resp)
}
[inline-code-end]