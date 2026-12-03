Пакетні завдання орендаря (імпорти, експорти, міграції сторінок...), від найновіших до найстаріших.

## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| type | string | query | Ні | Лише завдання цього типу, наприклад migrate-pages. |
| status | string | query | Ні | Лише завдання з цим статусом: requested, running, success або failed. |
| skip | integer | query | Ні | Скільки завдань пропустити, для посторінкового перегляду. |

## Відповідь

Повертає: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## Приклад

[inline-code-attrs-start title = 'Приклад GetBatchJobs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | Лише завдання цього типу, наприклад migrate-pages. (необов'язково)
	status := "status_example" // string | Лише завдання з цим статусом: requested, running, success або failed. (необов'язково)
	skip := int32(56) // int32 | Скільки завдань пропустити, для посторінкового перегляду. (необов'язково)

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