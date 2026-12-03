将投票附加到评论，或设置其已有投票的完整状态。

选项通过 id 进行匹配：发送带有现有选项 id 的选项会保留其投票（并采用新的标签和位置），发送不带 id 的选项会被添加，而列表中未包含的现有选项将连同其投票一起被删除。

如果删除了已有投票的投票项上的所有现有选项 id，则会删除所有投票，因此需要设置 replaceVotes=true。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | path | 是 |  |
| replaceVotes | boolean | query | 否 |  |

## 响应

返回：[`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## 示例

[inline-code-attrs-start title = 'PutPoll 示例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	replaceVotes := true // bool |  (可选)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.PutPoll(context.Background(), commentId).TenantId(tenantId).CommentPollPutInput(commentPollPutInput).ReplaceVotes(replaceVotes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "调用 `DefaultAPI.PutPoll` 时出错: %v\n", err)
		fmt.Fprintf(os.Stderr, "完整 HTTP 响应: %v\n", r)
	}
	// `PutPoll` 的响应: SavePollResponse
	fmt.Fprintf(os.Stdout, "`DefaultAPI.PutPoll` 的响应: %v\n", resp)
}
[inline-code-end]