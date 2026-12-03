Status, voortgang en, zodra voltooid, het resultaat van één batch job.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| id | string | path | Ja |  |

## Respons

Retourneert: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_job_api_response.go)

## Voorbeeld

[inline-code-attrs-start title = 'GetBatchJob Voorbeeld'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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