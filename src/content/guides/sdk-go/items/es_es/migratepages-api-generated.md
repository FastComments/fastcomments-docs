Pone en cola un trabajo por lotes que mueve comentarios, páginas y registros relacionados de un urlId o dominio a otro.
Las migraciones por "urlId" solo coinciden con el urlId exacto. Las migraciones por "domain" buscan/reemplazan el valor dentro de cada urlId y url.
Consulte con GET /api/v1/batch-jobs/{batchJobId}: cuando esté terminado, incluirá los resultados por migración y un undoId.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |

## Respuesta

Devuelve: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de MigratePages'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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