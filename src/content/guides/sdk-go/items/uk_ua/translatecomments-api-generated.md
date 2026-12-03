Перекладає вказані коментарі мовою віджета. Доступно лише тоді, коли відповідне правило налаштування віджета має Comment Translation зі значенням Automatic або Manual.

## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | path | Так |  |
| urlId | string | query | Так |  |
| sso | string | query | Ні |  |
| locale | string | query | Ні |  |

## Відповідь

Повертає: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_comment_translations_response.go)

## Приклад

[inline-code-attrs-start title = 'Приклад TranslateComments'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	commentTranslationsRequest := *openapiclient.NewCommentTranslationsRequest([]string{"CommentIds_example"}) // CommentTranslationsRequest | 
	sso := "sso_example" // string |  (необов'язково)
	locale := "locale_example" // string |  (необов'язково)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.TranslateComments(context.Background(), tenantId).UrlId(urlId).CommentTranslationsRequest(commentTranslationsRequest).Sso(sso).Locale(locale).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.TranslateComments``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TranslateComments`: CommentTranslationsResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.TranslateComments`: %v\n", resp)
}
[inline-code-end]