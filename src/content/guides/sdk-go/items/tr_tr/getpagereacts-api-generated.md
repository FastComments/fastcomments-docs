Bir sayfa için özel tepki sayıları, isteğe bağlı olarak tepki veren kullanıcılarla birlikte.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| urlId | string | query | Evet |  |
| includeUserInfo | string | query | Hayır | "public", özel profilli kullanıcıları hariç tutar, "include-private" onları dahil eder. |

## Yanıt

Döndürür: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_page_reacts_api_response.go)

## Örnek

[inline-code-attrs-start title = 'GetPageReacts Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | \"public\" omits users with private profiles, \"include-private\" includes them. (optional)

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