Μετρητής likes για μια σελίδα, προαιρετικά με τους χρήστες που έκαναν like.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| urlId | string | query | Ναι |  |
| includeUserInfo | string | query | Όχι | Το "public" παραλείπει χρήστες με ιδιωτικά προφίλ, το "include-private" τους συμπεριλαμβάνει. |

## Απάντηση

Επιστρέφει: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_page_likes_api_response.go)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα GetPageLikes'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | Το \"public\" παραλείπει χρήστες με ιδιωτικά προφίλ, το \"include-private\" τους συμπεριλαμβάνει. (optional)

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