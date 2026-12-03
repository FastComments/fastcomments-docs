투표(poll)에 투표 기록을 남기거나, 기존 투표를 다른 선택지로 이동합니다. 투표자는 투표당 최대 한 번만 투표할 수 있으므로, 동일한 투표자에 대해 이 API를 다시 호출하면 투표가 추가되는 것이 아니라 이동됩니다.

이 API는 사이트의 투표 설정을 따릅니다. 로그인한 사용자만 투표할 수 있도록 설정된 경우 anonUserId만 포함된 투표는 거부되며, 익명 투표는 IP별 투표별로 속도 제한이 적용됩니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |

## 응답

반환값: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_poll_vote_response.go)

## 예제

[inline-code-attrs-start title = 'CreatePollVote 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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