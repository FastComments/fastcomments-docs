Записати голос у опитуванні або перемістити наявний голос до іншого варіанту. Учасник має не більше одного голосу на
опитування, тому повторний виклик для того самого учасника переміщує його голос, а не додає новий.

Це дотримується налаштувань опитувань сайту: якщо голосування дозволене лише для авторизованих користувачів, голос лише з
anonUserId буде відхилено, а анонімні голоси обмежуються за частотою на IP на опитування.

## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |

## Відповідь

Повертає: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_poll_vote_response.go)

## Приклад

[inline-code-attrs-start title = 'Приклад CreatePollVote'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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