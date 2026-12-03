租戶的批次工作(匯入、匯出、頁面遷移等),最新的排在前面。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| type | string | query | 否 | 僅限此類型的工作,例如 migrate-pages。 |
| status | string | query | 否 | 僅限處於此狀態的工作:requested、running、success 或 failed。 |
| skip | integer | query | 否 | 要跳過的工作數量,用於分頁。 |

## 回應

回傳:[`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## 範例

[inline-code-attrs-start title = 'GetBatchJobs 範例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | 僅限此類型的工作,例如 migrate-pages。(選填)
	status := "status_example" // string | 僅限處於此狀態的工作:requested、running、success 或 failed。(選填)
	skip := int32(56) // int32 | 要跳過的工作數量,用於分頁。(選填)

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