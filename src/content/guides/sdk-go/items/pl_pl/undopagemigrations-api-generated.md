Kolejkuje zadanie wsadowe, które odwraca każdą migrację z jednego zadania migrate-pages, od najnowszych. Dostępne przez 90 dni.
Rekordy zmienione od czasu migracji pozostają nietknięte, więc późniejsza edycja nigdy nie zostanie nadpisana.
Odpytuj GET /api/v1/batch-jobs/{batchJobId}, aby uzyskać liczby przywróconych/pominiętych.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| undoId | string | path | Tak |  |

## Odpowiedź

Zwraca: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## Przykład

[inline-code-attrs-start title = 'Przykład UndoPageMigrations'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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