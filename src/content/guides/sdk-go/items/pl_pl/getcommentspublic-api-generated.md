req
tenantId
urlId

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Tak |  |
| urlId | string | query | Tak |  |
| page | integer | query | Nie |  |
| direction | string | query | Nie |  |
| sso | string | query | Nie |  |
| skip | integer | query | Nie |  |
| skipChildren | integer | query | Nie |  |
| limit | integer | query | Nie |  |
| limitChildren | integer | query | Nie |  |
| countChildren | boolean | query | Nie |  |
| fetchPageForCommentId | string | query | Nie |  |
| includeConfig | boolean | query | Nie |  |
| countAll | boolean | query | Nie |  |
| includei10n | boolean | query | Nie |  |
| locale | string | query | Nie |  |
| modules | string | query | Nie |  |
| isCrawler | boolean | query | Nie |  |
| includeNotificationCount | boolean | query | Nie |  |
| asTree | boolean | query | Nie |  |
| maxTreeDepth | integer | query | Nie |  |
| useFullTranslationIds | boolean | query | Nie |  |
| parentId | string | query | Nie |  |
| searchText | string | query | Nie |  |
| hashTags | array | query | Nie |  |
| userId | string | query | Nie |  |
| customConfigStr | string | query | Nie |  |
| afterCommentId | string | query | Nie |  |
| beforeCommentId | string | query | Nie |  |
| questionId | string | query | Nie |  |
| questionValue | integer | query | Nie |  |

## Odpowiedź

Zwraca: [`GetCommentsResponseWithPresencePublicComment`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_comments_response_with_presence_public_comment_.go)

## Przykład

[inline-code-attrs-start title = 'Przykład GetCommentsPublic'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	page := int32(56) // int32 |  (opcjonalnie)
	direction := openapiclient.SortDirections("OF") // SortDirections |  (opcjonalnie)
	sso := "sso_example" // string |  (opcjonalnie)
	skip := int32(56) // int32 |  (opcjonalnie)
	skipChildren := int32(56) // int32 |  (opcjonalnie)
	limit := int32(56) // int32 |  (opcjonalnie)
	limitChildren := int32(56) // int32 |  (opcjonalnie)
	countChildren := true // bool |  (opcjonalnie)
	fetchPageForCommentId := "fetchPageForCommentId_example" // string |  (opcjonalnie)
	includeConfig := true // bool |  (opcjonalnie)
	countAll := true // bool |  (opcjonalnie)
	includei10n := true // bool |  (opcjonalnie)
	locale := "locale_example" // string |  (opcjonalnie)
	modules := "modules_example" // string |  (opcjonalnie)
	isCrawler := true // bool |  (opcjonalnie)
	includeNotificationCount := true // bool |  (opcjonalnie)
	asTree := true // bool |  (opcjonalnie)
	maxTreeDepth := int32(56) // int32 |  (opcjonalnie)
	useFullTranslationIds := true // bool |  (opcjonalnie)
	parentId := "parentId_example" // string |  (opcjonalnie)
	searchText := "searchText_example" // string |  (opcjonalnie)
	hashTags := []string{"Inner_example"} // []string |  (opcjonalnie)
	userId := "userId_example" // string |  (opcjonalnie)
	customConfigStr := "customConfigStr_example" // string |  (opcjonalnie)
	afterCommentId := "afterCommentId_example" // string |  (opcjonalnie)
	beforeCommentId := "beforeCommentId_example" // string |  (opcjonalnie)
	questionId := "questionId_example" // string |  (opcjonalnie)
	questionValue := int32(56) // int32 |  (opcjonalnie)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.GetCommentsPublic(context.Background(), tenantId).UrlId(urlId).Page(page).Direction(direction).Sso(sso).Skip(skip).SkipChildren(skipChildren).Limit(limit).LimitChildren(limitChildren).CountChildren(countChildren).FetchPageForCommentId(fetchPageForCommentId).IncludeConfig(includeConfig).CountAll(countAll).Includei10n(includei10n).Locale(locale).Modules(modules).IsCrawler(isCrawler).IncludeNotificationCount(includeNotificationCount).AsTree(asTree).MaxTreeDepth(maxTreeDepth).UseFullTranslationIds(useFullTranslationIds).ParentId(parentId).SearchText(searchText).HashTags(hashTags).UserId(userId).CustomConfigStr(customConfigStr).AfterCommentId(afterCommentId).BeforeCommentId(beforeCommentId).QuestionId(questionId).QuestionValue(questionValue).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.GetCommentsPublic``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCommentsPublic`: GetCommentsResponseWithPresencePublicComment
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.GetCommentsPublic`: %v\n", resp)
}
[inline-code-end]