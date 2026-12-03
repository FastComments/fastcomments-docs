Uvrsti paketno opravilo, ki premakne komentarje, strani in povezane zapise iz enega urlId ali domene na drugega.
Migracije "urlId" se ujemajo samo z natančnim urlId. Migracije "domain" poiščejo/zamenjajo vrednost znotraj vsakega urlId in url.
Anketiraj GET /api/v1/batch-jobs/{batchJobId}: ko je opravljeno, vsebuje rezultate posameznih migracij in undoId.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |

## Odgovor

Vrne: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## Primer

[inline-code-attrs-start title = 'Primer MigratePages'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
		fmt.Fprintf(os.Stderr, "Napaka pri klicu `DefaultAPI.MigratePages``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Poln HTTP odgovor: %v\n", r)
	}
	// odgovor od `MigratePages`: QueuePageMigrationJobAPIResponse
	fmt.Fprintf(os.Stdout, "Odgovor od `DefaultAPI.MigratePages`: %v\n", resp)
}
[inline-code-end]