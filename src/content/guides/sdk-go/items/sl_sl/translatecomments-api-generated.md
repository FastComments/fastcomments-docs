Prevede podane komentarje v jezik widgeta. Na voljo le, kadar ima pripadajoče pravilo prilagoditve widgeta nastavljeno možnost Comment Translation na Automatic ali Manual.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| urlId | string | query | Da |  |
| sso | string | query | Ne |  |
| locale | string | query | Ne |  |

## Odgovor

Vrne: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_comment_translations_response.go)

## Primer

[inline-code-attrs-start title = 'Primer TranslateComments'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	sso := "sso_example" // string |  (neobvezno)
	locale := "locale_example" // string |  (neobvezno)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.TranslateComments(context.Background(), tenantId).UrlId(urlId).CommentTranslationsRequest(commentTranslationsRequest).Sso(sso).Locale(locale).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Napaka pri klicu `PublicAPI.TranslateComments``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Poln HTTP odgovor: %v\n", r)
	}
	// odgovor od `TranslateComments`: CommentTranslationsResponse
	fmt.Fprintf(os.Stdout, "Odgovor od `PublicAPI.TranslateComments`: %v\n", resp)
}
[inline-code-end]