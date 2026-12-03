I job batch del tenant (importazioni, esportazioni, migrazioni di pagine...), dal più recente.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| type | string | query | No | Solo i job di questo tipo, ad esempio migrate-pages. |
| status | string | query | No | Solo i job con questo stato: requested, running, success o failed. |
| skip | integer | query | No | Quanti job saltare, per la paginazione. |

## Risposta

Restituisce: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## Esempio

[inline-code-attrs-start title = 'Esempio di GetBatchJobs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | Solo i job di questo tipo, ad esempio migrate-pages. (opzionale)
	status := "status_example" // string | Solo i job con questo stato: requested, running, success o failed. (opzionale)
	skip := int32(56) // int32 | Quanti job saltare, per la paginazione. (opzionale)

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