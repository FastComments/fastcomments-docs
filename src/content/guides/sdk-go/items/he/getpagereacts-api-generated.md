ספירות תגובות מותאמות אישית עבור דף, אופציונלית עם המשתמשים שהגיבו.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| urlId | string | query | כן |  |
| includeUserInfo | string | query | לא | "public" משמיט משתמשים עם פרופילים פרטיים, "include-private" כולל אותם. |

## תשובה

מחזיר: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_page_reacts_api_response.go)

## דוגמה

[inline-code-attrs-start title = 'דוגמת GetPageReacts'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	resp, r, err := apiClient.DefaultAPI.GetPageReacts(context.Background()).TenantId(tenantId).UrlId(urlId).IncludeUserInfo(includeUserInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetPageReacts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPageReacts`: GetPageReactsAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetPageReacts`: %v\n", resp)
}
[inline-code-end]