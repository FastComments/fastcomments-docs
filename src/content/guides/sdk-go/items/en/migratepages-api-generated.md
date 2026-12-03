Queues a batch job that moves comments, pages and related records from one urlId or domain to another.
"urlId" migrations only match the exact urlId. "domain" migrations find/replace the value inside every urlId and url.
Poll GET /api/v1/batch-jobs/{batchJobId}: once it is done it carries per-migration results and an undoId.

## Parameters

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |

## Response

Returns: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## Example

[inline-code-attrs-start title = 'MigratePages Example'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	migrateAPIPagesData := *openapiclient.NewMigrateAPIPagesData([]openapiclient.PageMigration{*openapiclient.NewPageMigration("From_example", "To_example", openapiclient.PageMigrationType("urlId"))}) // MigrateAPIPagesData | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.MigratePages(context.Background()).TenantId(tenantId).MigrateAPIPagesData(migrateAPIPagesData).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.MigratePages``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `MigratePages`: QueuePageMigrationJobAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.MigratePages`: %v\n", resp)
}
[inline-code-end]
