투표를 취소합니다. 투표가 이루어진 선택지는 집계를 다시 반환합니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| id | string | path | 예 |  |

## 응답

반환값: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_delete_poll_vote_response.go)

## 예제

[inline-code-attrs-start title = 'DeletePollVote 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	// response from `DeletePollVote`: DeletePollVoteResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.DeletePollVote`: %v\n", resp)
}
[inline-code-end]