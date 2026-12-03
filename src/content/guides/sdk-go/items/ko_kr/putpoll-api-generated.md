댓글에 투표를 추가하거나, 이미 존재하는 투표의 전체 상태를 설정합니다.

옵션은 id로 매칭됩니다: 기존 옵션의 id와 함께 전송된 옵션은 투표 수를 유지하며(새 라벨과 위치를 적용합니다), id 없이 전송된 옵션은 추가되고, 목록에서 누락된 기존 옵션은 해당 옵션에 대한 투표와 함께 제거됩니다.

투표가 있는 상태에서 기존 옵션 id를 하나도 유지하지 않으면 모든 투표가 삭제되므로, 이 경우 replaceVotes=true가 필요합니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| commentId | string | path | 예 |  |
| replaceVotes | boolean | query | 아니요 |  |

## 응답

반환값: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## 예제

[inline-code-attrs-start title = 'PutPoll 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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