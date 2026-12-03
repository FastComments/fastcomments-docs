Hangi seçeneğe kim oy verdi. Anonim anketler asla yanıt vermez, yalnızca yöneticilere açık anketler yalnızca bir yönetici veya moderatör için yanıt verir.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | path | Evet |  |
| commentId | string | path | Evet |  |
| urlId | string | query | Hayır |  |
| page | integer | query | Hayır |  |
| search | string | query | Hayır |  |
| sso | string | query | Hayır |  |

## Yanıt

Döndürür: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_voter_names_success_response.go)

## Örnek

[inline-code-attrs-start title = 'GetPollVoters Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	commentId := "commentId_example" // string | 
	urlId := "urlId_example" // string |  (optional)
	page := int32(56) // int32 |  (optional)
	search := "search_example" // string |  (optional)
	sso := "sso_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.GetPollVoters(context.Background(), tenantId, commentId).UrlId(urlId).Page(page).Search(search).Sso(sso).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.GetPollVoters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPollVoters`: GetPollVoterNamesSuccessResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.GetPollVoters`: %v\n", resp)
}
[inline-code-end]