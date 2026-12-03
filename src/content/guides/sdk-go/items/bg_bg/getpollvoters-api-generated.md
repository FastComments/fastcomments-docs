Кой гласува за кой вариант. Анонимните анкети никога не връщат отговор, а анкетите само за администратори връщат отговор само за администратор или модератор.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| commentId | string | path | Да |  |
| urlId | string | query | Не |  |
| page | integer | query | Не |  |
| search | string | query | Не |  |
| sso | string | query | Не |  |

## Отговор

Връща: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_voter_names_success_response.go)

## Пример

[inline-code-attrs-start title = 'Пример за GetPollVoters'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	urlId := "urlId_example" // string |  (optional)
	page := int32(56) // int32 |  (optional)
	search := "search_example" // string |  (optional)
	sso := "sso_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.GetPollVoters(context.Background(), tenantId, commentId).UrlId(urlId).Page(page).Search(search).Sso(sso).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.GetPollVoters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPollVoters`: GetPollVoterNamesSuccessResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.GetPollVoters`: %v\n", resp)
}
[inline-code-end]