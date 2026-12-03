페이지의 좋아요 수, 좋아요한 사용자를 선택적으로 포함할 수 있습니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| urlId | string | query | 예 |  |
| includeUserInfo | string | query | 아니요 | "public"은 비공개 프로필 사용자를 제외하고, "include-private"은 포함합니다. |

## 응답

반환값: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_page_likes_api_response.go)

## 예제

[inline-code-attrs-start title = 'GetPageLikes 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | \"public\"은 비공개 프로필 사용자를 제외하고, \"include-private\"은 포함합니다. (optional)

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