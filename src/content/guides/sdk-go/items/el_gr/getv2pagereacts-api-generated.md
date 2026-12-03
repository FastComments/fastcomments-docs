## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ναι |  |
| urlId | string | query | Ναι |  |
| sso | string | query | Όχι |  |
| includeUserInfo | string | query | Όχι | Όταν οριστεί, επιστρέφει τους χρήστες για κάθε react id (avatars και ονόματα χρηστών). Γίνεται αποδοχή μόνο του "public", το οποίο παραλείπει τα ιδιωτικά προφίλ. |

## Απάντηση

Επιστρέφει: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_v2_page_reacts.go)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα GetV2PageReacts'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	sso := "sso_example" // string |  (optional)
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | Όταν οριστεί, επιστρέφει τους χρήστες για κάθε react id (avatars και ονόματα χρηστών). Γίνεται αποδοχή μόνο του \"public\", το οποίο παραλείπει τα ιδιωτικά προφίλ. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.GetV2PageReacts(context.Background(), tenantId).UrlId(urlId).Sso(sso).IncludeUserInfo(includeUserInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.GetV2PageReacts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetV2PageReacts`: GetV2PageReacts
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.GetV2PageReacts`: %v\n", resp)
}
[inline-code-end]