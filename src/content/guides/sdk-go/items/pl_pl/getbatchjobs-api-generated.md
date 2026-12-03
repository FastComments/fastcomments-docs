Zadania wsadowe dzierżawy (importy, eksporty, migracje stron...), od najnowszych.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| type | string | query | Nie | Tylko zadania tego typu, np. migrate-pages. |
| status | string | query | Nie | Tylko zadania o tym statusie: requested, running, success lub failed. |
| skip | integer | query | Nie | Ile zadań pominąć, dla stronicowania. |

## Odpowiedź

Zwraca: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## Przykład

[inline-code-attrs-start title = 'Przykład GetBatchJobs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | Tylko zadania tego typu, np. migrate-pages. (opcjonalne)
	status := "status_example" // string | Tylko zadania o tym statusie: requested, running, success lub failed. (opcjonalne)
	skip := int32(56) // int32 | Ile zadań pominąć, dla stronicowania. (opcjonalne)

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