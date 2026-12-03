Пакетните задачи на наемателя (импортиране, експортиране, миграции на страници...), най-новите първо.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| type | string | query | Не | Само задачи от този тип, например migrate-pages. |
| status | string | query | Не | Само задачи с този статус: requested, running, success или failed. |
| skip | integer | query | Не | Колко задачи да бъдат пропуснати, за пагинация. |

## Отговор

Връща: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## Пример

[inline-code-attrs-start title = 'Пример за GetBatchJobs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | Само задачи от този тип, например migrate-pages. (по избор)
	status := "status_example" // string | Само задачи с този статус: requested, running, success или failed. (по избор)
	skip := int32(56) // int32 | Колко задачи да бъдат пропуснати, за пагинация. (по избор)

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