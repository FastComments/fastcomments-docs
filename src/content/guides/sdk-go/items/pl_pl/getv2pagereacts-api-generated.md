## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Tak |  |
| urlId | string | query | Tak |  |
| sso | string | query | Nie |  |
| includeUserInfo | string | query | Nie | Po ustawieniu zwraca użytkowników dla każdego identyfikatora reakcji (awatary i nazwy użytkowników). Akceptowana jest tylko wartość "public", która pomija prywatne profile. |

## Odpowiedź

Zwraca: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_v2_page_reacts.go)

## Przykład

[inline-code-attrs-start title = 'Przykład GetV2PageReacts'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	sso := "sso_example" // string |  (opcjonalne)
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | Po ustawieniu zwraca użytkowników dla każdego identyfikatora reakcji (awatary i nazwy użytkowników). Akceptowana jest tylko wartość \"public\", która pomija prywatne profile. (opcjonalne)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.GetV2PageReacts(context.Background(), tenantId).UrlId(urlId).Sso(sso).IncludeUserInfo(includeUserInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.GetV2PageReacts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// odpowiedź z `GetV2PageReacts`: GetV2PageReacts
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.GetV2PageReacts`: %v\n", resp)
}
[inline-code-end]