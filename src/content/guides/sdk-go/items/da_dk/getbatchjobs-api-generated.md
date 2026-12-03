Lejerens batch-jobs (imports, eksporter, side-migreringer...), nyeste først.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| type | string | query | Nej | Kun jobs af denne type, for eksempel migrate-pages. |
| status | string | query | Nej | Kun jobs med denne status: requested, running, success eller failed. |
| skip | integer | query | Nej | Hvor mange jobs der skal springes over, til paginering. |

## Svar

Returnerer: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## Eksempel

[inline-code-attrs-start title = 'GetBatchJobs Eksempel'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | Kun jobs af denne type, for eksempel migrate-pages. (optional)
	status := "status_example" // string | Kun jobs med denne status: requested, running, success eller failed. (optional)
	skip := int32(56) // int32 | Hvor mange jobs der skal springes over, til paginering. (optional)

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