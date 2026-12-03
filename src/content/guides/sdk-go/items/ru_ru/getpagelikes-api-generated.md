Количество лайков для страницы, опционально с пользователями, которые её лайкнули.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| urlId | string | query | Да |  |
| includeUserInfo | string | query | Нет | "public" исключает пользователей с приватными профилями, "include-private" включает их. |

## Ответ

Возвращает: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_page_likes_api_response.go)

## Пример

[inline-code-attrs-start title = 'Пример GetPageLikes'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	urlId := "urlId_example" // string | 
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | \"public\" исключает пользователей с приватными профилями, \"include-private\" включает их. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetPageLikes(context.Background()).TenantId(tenantId).UrlId(urlId).IncludeUserInfo(includeUserInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetPageLikes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPageLikes`: GetPageLikesAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetPageLikes`: %v\n", resp)
}
[inline-code-end]