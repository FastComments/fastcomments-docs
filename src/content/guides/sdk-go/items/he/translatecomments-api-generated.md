מתרגם את התגובות הנתונות ללוקאל של הווידג'ט. זמין רק כאשר כלל ההתאמה האישית של הווידג'ט מוגדר עם Comment Translation כ-Automatic או Manual.

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | path | Yes |  |
| urlId | string | query | Yes |  |
| sso | string | query | No |  |
| locale | string | query | No |  |

## תגובה

מחזיר: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_comment_translations_response.go)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-TranslateComments'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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