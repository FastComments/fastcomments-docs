Verilen yorumları widget yerel ayarına çevirir. Yalnızca eşleşen widget özelleştirme kuralında Comment Translation ayarı Automatic veya Manual olarak yapıldığında kullanılabilir.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | path | Evet |  |
| urlId | string | query | Evet |  |
| sso | string | query | Hayır |  |
| locale | string | query | Hayır |  |

## Yanıt

Döndürür: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_comment_translations_response.go)

## Örnek

[inline-code-attrs-start title = 'TranslateComments Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	sso := "sso_example" // string |  (optional)
	locale := "locale_example" // string |  (optional)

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