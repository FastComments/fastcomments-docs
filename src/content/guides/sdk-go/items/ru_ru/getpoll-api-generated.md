## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | path | Да |  |

## Ответ

Возвращает: [`GetPollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_response.go)

## Пример

[inline-code-attrs-start title = 'Пример GetPoll'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	commentId := "commentId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetPoll(context.Background(), commentId).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetPoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// ответ от `GetPoll`: GetPollResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetPoll`: %v\n", resp)
}
[inline-code-end]