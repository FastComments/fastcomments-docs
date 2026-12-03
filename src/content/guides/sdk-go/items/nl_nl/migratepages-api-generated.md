Plaatst een batchtaak in de wachtrij die opmerkingen, pagina's en gerelateerde records verplaatst van de ene urlId of domein naar de andere.
"urlId"-migraties matchen alleen de exacte urlId. "domain"-migraties zoeken/vervangen de waarde in elke urlId en url.
Poll GET /api/v1/batch-jobs/{batchJobId}: zodra deze klaar is, bevat deze per-migratie resultaten en een undoId.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Respons

Geeft terug: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## Voorbeeld

[inline-code-attrs-start title = 'MigratePages Voorbeeld'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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