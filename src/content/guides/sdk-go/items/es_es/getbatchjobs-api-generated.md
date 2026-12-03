Los trabajos por lotes del tenant (importaciones, exportaciones, migraciones de páginas...), los más recientes primero.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |
| type | string | query | No | Solo los trabajos de este tipo, por ejemplo migrate-pages. |
| status | string | query | No | Solo los trabajos con este estado: requested, running, success o failed. |
| skip | integer | query | No | Cuántos trabajos omitir, para paginación. |

## Respuesta

Devuelve: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de GetBatchJobs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | Solo los trabajos de este tipo, por ejemplo migrate-pages. (opcional)
	status := "status_example" // string | Solo los trabajos con este estado: requested, running, success o failed. (opcional)
	skip := int32(56) // int32 | Cuántos trabajos omitir, para paginación. (opcional)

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