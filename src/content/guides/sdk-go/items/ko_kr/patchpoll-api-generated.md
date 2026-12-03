투표의 집계를 유지한 채로 투표를 그 자리에서 편집합니다: 질문을 변경하거나, 옵션의 라벨을 다시 지정하거나, 투표를 닫거나 다시 열거나, 투표자를 볼 수 있는 대상을 변경할 수 있습니다. 옵션은 id로 지정됩니다 - 옵션을 추가, 제거 또는 재정렬하려면 전체 목록을 PUT하세요.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| commentId | string | path | 예 |  |

## 응답

반환값: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## 예제

[inline-code-attrs-start title = 'PatchPoll 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.PatchPoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PatchPoll`: SavePollResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.PatchPoll`: %v\n", resp)
}
[inline-code-end]