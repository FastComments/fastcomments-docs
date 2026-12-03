Tek bir toplu işin (batch job) durumu, ilerlemesi ve tamamlandığında sonucu.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| id | string | path | Evet |  |

## Yanıt

Döndürür: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_job_api_response.go)

## Örnek

[inline-code-attrs-start title = 'GetBatchJob Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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