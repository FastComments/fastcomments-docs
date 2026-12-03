Accoda un job batch che sposta commenti, pagine e record correlati da un urlId o dominio a un altro.
Le migrazioni "urlId" corrispondono solo all'urlId esatto. Le migrazioni "domain" trovano/sostituiscono il valore all'interno di ogni urlId e url.
Interroga con GET /api/v1/batch-jobs/{batchJobId}: una volta completato, contiene i risultati per ogni migrazione e un undoId.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |

## Risposta

Restituisce: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## Esempio

[inline-code-attrs-start title = 'Esempio di MigratePages'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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