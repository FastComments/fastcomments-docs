谁投票给了哪个选项。匿名投票从不返回投票者，仅管理员可见的投票只对管理员或版主返回结果。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 是 |  |
| commentId | string | path | 是 |  |
| urlId | string | query | 否 |  |
| page | integer | query | 否 |  |
| search | string | query | 否 |  |
| sso | string | query | 否 |  |

## 响应

返回：[`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_voter_names_success_response.go)

## 示例

[inline-code-attrs-start title = 'GetPollVoters 示例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	urlId := "urlId_example" // string |  (optional)
	page := int32(56) // int32 |  (optional)
	search := "search_example" // string |  (optional)
	sso := "sso_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.GetPollVoters(context.Background(), tenantId, commentId).UrlId(urlId).Page(page).Search(search).Sso(sso).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.GetPollVoters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPollVoters`: GetPollVoterNamesSuccessResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.GetPollVoters`: %v\n", resp)
}
[inline-code-end]