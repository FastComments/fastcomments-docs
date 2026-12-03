## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| id | string | path | Evet |  |

## Yanıt

Döndürür: [`GetPollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_vote_response.go)

## Örnek

[inline-code-attrs-start title = 'GetPollVote Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	resp, r, err := apiClient.DefaultAPI.GetPollVote(context.Background(), id).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "`DefaultAPI.GetPollVote` çağrılırken hata oluştu: %v\n", err)
		fmt.Fprintf(os.Stderr, "Tam HTTP yanıtı: %v\n", r)
	}
	// `GetPollVote` kaynağından yanıt: GetPollVoteResponse
	fmt.Fprintf(os.Stdout, "`DefaultAPI.GetPollVote` kaynağından yanıt: %v\n", resp)
}
[inline-code-end]