テナントのバッチジョブ(インポート、エクスポート、ページ移行など)を新しい順に返します。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| type | string | query | いいえ | このタイプのジョブのみ。例: migrate-pages。 |
| status | string | query | いいえ | このステータスのジョブのみ: requested、running、success、failed。 |
| skip | integer | query | いいえ | ページングのためにスキップするジョブ数。 |

## レスポンス

戻り値: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## 例

[inline-code-attrs-start title = 'GetBatchJobs の例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | このタイプのジョブのみ。例: migrate-pages。(省略可能)
	status := "status_example" // string | このステータスのジョブのみ: requested、running、success、failed。(省略可能)
	skip := int32(56) // int32 | ページングのためにスキップするジョブ数。(省略可能)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetBatchJobs(context.Background()).TenantId(tenantId).Type_(type_).Status(status).Skip(skip).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetBatchJobs``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBatchJobs`: GetBatchJobsAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetBatchJobs`: %v\n", resp)
}
[inline-code-end]