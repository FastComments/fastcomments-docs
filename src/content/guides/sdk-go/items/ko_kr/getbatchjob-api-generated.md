하나의 배치 작업에 대한 상태, 진행률, 그리고 완료된 경우의 결과입니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| id | string | path | 예 |  |

## 응답

반환값: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_job_api_response.go)

## 예제

[inline-code-attrs-start title = 'GetBatchJob 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	resp, r, err := apiClient.DefaultAPI.GetBatchJob(context.Background(), id).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetBatchJob``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBatchJob`: GetBatchJobAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetBatchJob`: %v\n", resp)
}
[inline-code-end]