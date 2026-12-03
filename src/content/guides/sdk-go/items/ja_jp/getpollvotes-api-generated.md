1つの投票の集計の背後にある個々の投票。古い順。

投票はコメントに属するため、投票は常に1つの投票(ポール)ずつ読み取られます - commentId が必須です。これにより、すべてのクエリがコレクションが既に持っているインデックスを使用します。

投票のプライバシー設定に従います:匿名投票の投票内容は読み取れません(poll-anonymous)。ここでも、id による取得でも同様です。

## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| commentId | string | query | はい |  |
| voterId | string | query | いいえ |  |
| optionId | string | query | いいえ |  |
| skip | integer | query | いいえ |  |

## レスポンス

戻り値: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_votes_response.go)

## 例

[inline-code-attrs-start title = 'GetPollVotes の例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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