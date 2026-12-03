租户的批量任务（导入、导出、页面迁移等），按最新优先排序。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| type | string | query | 否 | 仅返回该类型的任务，例如 migrate-pages。 |
| status | string | query | 否 | 仅返回处于该状态的任务：requested、running、success 或 failed。 |
| skip | integer | query | 否 | 分页时跳过的任务数量。 |

## 响应

返回：[`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## 示例

[inline-code-attrs-start title = 'GetBatchJobs 示例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | 仅返回该类型的任务，例如 migrate-pages。（可选）
	status := "status_example" // string | 仅返回处于该状态的任务：requested、running、success 或 failed。（可选）
	skip := int32(56) // int32 | 分页时跳过的任务数量。（可选）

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