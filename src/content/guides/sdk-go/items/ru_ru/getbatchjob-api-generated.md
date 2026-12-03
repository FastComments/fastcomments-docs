Статус, прогресс и, после завершения, результат одного пакетного задания.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| id | string | path | Да |  |

## Ответ

Возвращает: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_job_api_response.go)

## Пример

[inline-code-attrs-start title = 'Пример GetBatchJob'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	id := "id_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetBatchJob(context.Background(), id).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetBatchJob``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// ответ от `GetBatchJob`: GetBatchJobAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetBatchJob`: %v\n", resp)
}
[inline-code-end]