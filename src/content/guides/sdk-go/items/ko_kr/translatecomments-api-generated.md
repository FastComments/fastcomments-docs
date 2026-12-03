주어진 댓글들을 위젯 로케일로 번역합니다. 일치하는 위젯 커스터마이제이션 규칙의 Comment Translation이 Automatic 또는 Manual로 설정된 경우에만 사용할 수 있습니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 예 |  |
| urlId | string | query | 예 |  |
| sso | string | query | 아니요 |  |
| locale | string | query | 아니요 |  |

## 응답

반환값: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_comment_translations_response.go)

## 예제

[inline-code-attrs-start title = 'TranslateComments 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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