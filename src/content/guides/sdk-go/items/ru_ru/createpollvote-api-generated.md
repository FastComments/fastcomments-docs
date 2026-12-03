Записать голос в опросе или переместить существующий голос на другой вариант. У избирателя может быть не более одного голоса в каждом опросе, поэтому повторный вызов для того же избирателя перемещает его голос, а не добавляет новый.

Действие подчиняется настройкам опросов сайта: если голосование разрешено только авторизованным пользователям, голос с одним лишь anonUserId отклоняется, а анонимные голоса ограничиваются по частоте на IP на каждый опрос.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Ответ

Возвращает: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_poll_vote_response.go)

## Пример

[inline-code-attrs-start title = 'Пример CreatePollVote'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	createPollVoteBody := *openapiclient.NewCreatePollVoteBody("CommentId_example", "OptionId_example") // CreatePollVoteBody | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.CreatePollVote(context.Background()).TenantId(tenantId).CreatePollVoteBody(createPollVoteBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.CreatePollVote``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePollVote`: CreatePollVoteResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.CreatePollVote`: %v\n", resp)
}
[inline-code-end]