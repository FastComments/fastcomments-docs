מספר הלייקים עבור דף, אופציונלית עם המשתמשים שאהבו אותו.

## Parameters

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| urlId | string | query | Yes |  |
| includeUserInfo | string | query | No | "public" משמיט משתמשים עם פרופילים פרטיים, "include-private" כולל אותם. |

## Response

מחזיר: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_page_likes_api_response.go)

## Example

[inline-code-attrs-start title = 'דוגמת GetPageLikes'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | \"public\" משמיט משתמשים עם פרופילים פרטיים, \"include-private\" כולל אותם. (optional)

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