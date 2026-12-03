Kiracının toplu işleri (içe aktarmalar, dışa aktarmalar, sayfa geçişleri...), en yeniden eskiye doğru sıralanmış.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| type | string | query | Hayır | Yalnızca bu türdeki işler, örneğin migrate-pages. |
| status | string | query | Hayır | Yalnızca bu durumda olan işler: requested, running, success veya failed. |
| skip | integer | query | Hayır | Sayfalama için atlanacak iş sayısı. |

## Yanıt

Döndürür: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## Örnek

[inline-code-attrs-start title = 'GetBatchJobs Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | Yalnızca bu türdeki işler, örneğin migrate-pages. (optional)
	status := "status_example" // string | Yalnızca bu durumda olan işler: requested, running, success veya failed. (optional)
	skip := int32(56) // int32 | Sayfalama için atlanacak iş sayısı. (optional)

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