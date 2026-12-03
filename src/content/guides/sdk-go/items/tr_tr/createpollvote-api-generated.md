Bir ankette oy verin veya mevcut bir oyu farklı bir seçeneğe taşıyın. Bir seçmenin anket başına en fazla bir oyu vardır, bu nedenle aynı seçmen için bu çağrının tekrar yapılması yeni bir oy eklemek yerine mevcut oyunu taşır.

Bu işlem, sitenin anket ayarlarına uyar: oylama yalnızca giriş yapmış kullanıcılarla sınırlıysa, yalnızca anonUserId içeren bir oy reddedilir ve anonim oylar IP başına anket başına hız sınırına tabidir.

## Parametreler

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |

## Yanıt

Döndürür: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_poll_vote_response.go)

## Örnek

[inline-code-attrs-start title = 'CreatePollVote Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	createPollVoteBody := *openapiclient.NewCreatePollVoteBody("CommentId_example", "OptionId_example") // CreatePollVoteBody | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.CreatePollVote(context.Background()).TenantId(tenantId).CreatePollVoteBody(createPollVoteBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.CreatePollVote``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePollVote`: CreatePollVoteResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.CreatePollVote`: %v\n", resp)
}
[inline-code-end]