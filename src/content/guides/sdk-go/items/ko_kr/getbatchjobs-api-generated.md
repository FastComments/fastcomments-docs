테넌트의 배치 작업(가져오기, 내보내기, 페이지 마이그레이션 등), 최신 항목부터 순서대로 표시합니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| type | string | query | 아니요 | 이 타입의 작업만 표시합니다. 예: migrate-pages. |
| status | string | query | 아니요 | 이 상태의 작업만 표시합니다: requested, running, success 또는 failed. |
| skip | integer | query | 아니요 | 페이징을 위해 건너뛸 작업 수입니다. |

## 응답

반환값: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## 예제

[inline-code-attrs-start title = 'GetBatchJobs 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | 이 타입의 작업만 표시합니다. 예: migrate-pages. (선택 사항)
	status := "status_example" // string | 이 상태의 작업만 표시합니다: requested, running, success 또는 failed. (선택 사항)
	skip := int32(56) // int32 | 페이징을 위해 건너뛸 작업 수입니다. (선택 사항)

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