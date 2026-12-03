Accoda un job batch che inverte ogni migrazione di un job migrate-pages, dal più recente. Disponibile per 90 giorni.
I record modificati dopo la migrazione vengono lasciati invariati, quindi una modifica successiva non viene mai sovrascritta.
Interroga GET /api/v1/batch-jobs/{batchJobId} per i conteggi ripristinati/saltati.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| undoId | string | path | Sì |  |

## Risposta

Restituisce: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## Esempio

[inline-code-attrs-start title = 'Esempio di UndoPageMigrations'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	undoId := "undoId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.UndoPageMigrations(context.Background(), undoId).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.UndoPageMigrations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UndoPageMigrations`: QueuePageMigrationJobAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.UndoPageMigrations`: %v\n", resp)
}
[inline-code-end]