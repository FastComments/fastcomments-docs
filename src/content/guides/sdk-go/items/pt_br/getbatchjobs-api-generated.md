Os trabalhos em lote do tenant (importações, exportações, migrações de páginas...), do mais recente para o mais antigo.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| type | string | query | Não | Apenas trabalhos deste tipo, por exemplo migrate-pages. |
| status | string | query | Não | Apenas trabalhos neste status: requested, running, success ou failed. |
| skip | integer | query | Não | Quantos trabalhos pular, para paginação. |

## Resposta

Retorna: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de GetBatchJobs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | Apenas trabalhos deste tipo, por exemplo migrate-pages. (opcional)
	status := "status_example" // string | Apenas trabalhos neste status: requested, running, success ou failed. (opcional)
	skip := int32(56) // int32 | Quantos trabalhos pular, para paginação. (opcional)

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