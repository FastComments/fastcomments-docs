Bir ankete yorum ekleyin veya zaten sahip olduğu anketin tam durumunu ayarlayın.

Seçenekler id ile eşleştirilir: mevcut bir seçeneğin id'si ile gönderilen seçenek oylarını korur (ve yeni etiket ile konumu alır), id olmadan gönderilen seçenek eklenir ve listede yer almayan mevcut seçenekler, üzerinde verilen oylarla birlikte kaldırılır.

Oyu olan bir ankette hiçbir mevcut seçenek id'sinin tutulmaması tüm oyları siler, bu nedenle replaceVotes=true gereklidir.

## Parametreler

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | path | Yes |  |
| replaceVotes | boolean | query | No |  |

## Yanıt

Döndürür: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## Örnek

[inline-code-attrs-start title = 'PutPoll Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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