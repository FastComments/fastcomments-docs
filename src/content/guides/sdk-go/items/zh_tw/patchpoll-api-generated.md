原位編輯投票並保留其票數統計：更改問題、重新命名選項、關閉或重新開啟投票，
或更改誰可以查看投票者。選項透過 id 定位 - 若要新增、移除或重新排序選項，請 PUT 完整清單。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | path | 是 |  |

## 回應

回傳：[`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## 範例

[inline-code-attrs-start title = 'PatchPoll 範例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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