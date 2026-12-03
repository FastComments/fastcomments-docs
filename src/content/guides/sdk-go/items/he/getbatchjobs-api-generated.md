עבודות האצווה של הטננט (ייבוא, ייצוא, העברות דפים...), מהחדשה לישנה.

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| type | string | query | No | רק עבודות מהסוג הזה, לדוגמה migrate-pages. |
| status | string | query | No | רק עבודות בסטטוס הזה: requested, running, success או failed. |
| skip | integer | query | No | כמה עבודות לדלג עליהן, לצורך עימוד. |

## תגובה

מחזיר: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## דוגמה

[inline-code-attrs-start title = 'דוגמת GetBatchJobs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | רק עבודות מהסוג הזה, לדוגמה migrate-pages. (optional)
	status := "status_example" // string | רק עבודות בסטטוס הזה: requested, running, success או failed. (optional)
	skip := int32(56) // int32 | כמה עבודות לדלג עליהן, לצורך עימוד. (optional)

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