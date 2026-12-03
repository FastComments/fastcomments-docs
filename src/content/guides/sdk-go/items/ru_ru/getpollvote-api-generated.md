## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| id | string | path | Да |  |

## Ответ

Возвращает: [`GetPollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_vote_response.go)

## Пример

[inline-code-attrs-start title = 'Пример GetPollVote'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	resp, r, err := apiClient.DefaultAPI.GetPollVote(context.Background(), id).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Ошибка при вызове `DefaultAPI.GetPollVote``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Полный HTTP-ответ: %v\n", r)
	}
	// response from `GetPollVote`: GetPollVoteResponse
	fmt.Fprintf(os.Stdout, "Ответ от `DefaultAPI.GetPollVote`: %v\n", resp)
}
[inline-code-end]