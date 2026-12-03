페이지의 커스텀 리액트 카운트, 선택적으로 리액트한 사용자 포함.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| urlId | string | query | 예 |  |
| includeUserInfo | string | query | 아니요 | "public"은 비공개 프로필 사용자를 생략하고, "include-private"은 포함합니다. |

## 응답

반환값: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_page_reacts_api_response.go)

## 예제

[inline-code-attrs-start title = 'GetPageReacts 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | \"public\"은 비공개 프로필 사용자를 생략하고, \"include-private\"은 포함합니다. (optional)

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