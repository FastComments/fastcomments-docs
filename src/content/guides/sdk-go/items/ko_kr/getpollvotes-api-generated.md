한 설문(poll)의 집계 결과를 이루는 개별 투표들로, 오래된 순서부터 정렬됩니다.

설문은 댓글에 속하므로, 투표는 항상 한 번에 한 설문씩만 읽을 수 있습니다 - commentId가 필수입니다. 이를 통해 모든 쿼리가 컬렉션이 이미 가지고 있는 인덱스를 사용하게 됩니다.

설문의 프라이버시 설정을 따릅니다: 익명 설문의 투표는 여기서든 id로든 읽을 수 없습니다 (poll-anonymous).

## Parameters

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | query | Yes |  |
| voterId | string | query | No |  |
| optionId | string | query | No |  |
| skip | integer | query | No |  |

## Response

반환값: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_votes_response.go)

## Example

[inline-code-attrs-start title = 'GetPollVotes 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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