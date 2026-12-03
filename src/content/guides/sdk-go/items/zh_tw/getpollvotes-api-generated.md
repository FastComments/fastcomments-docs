單一投票所屬計票背後的個別投票紀錄，由最舊開始排列。

投票屬於某則留言，因此投票紀錄一次只能讀取一個投票 - commentId 為必填。這樣可確保每個查詢都使用集合既有的索引。

遵守投票的隱私設定：匿名投票的投票紀錄無法被讀取（poll-anonymous），無論是透過此端點或依 id 查詢。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | query | 是 |  |
| voterId | string | query | 否 |  |
| optionId | string | query | 否 |  |
| skip | integer | query | 否 |  |

## 回應

回傳：[`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_votes_response.go)

## 範例

[inline-code-attrs-start title = 'GetPollVotes 範例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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