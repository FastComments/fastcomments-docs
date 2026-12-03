## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| sso | string | query | Nein |  |
| includeUserInfo | string | query | Nein | Wenn gesetzt, werden die Benutzer zurückgegeben, denen die Seite gefallen hat (Avatare und Benutzernamen). Nur „public" wird akzeptiert, wodurch private Profile ausgeschlossen werden. |

## Antwort

Gibt zurück: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_v1_page_likes.go)

## Beispiel

[inline-code-attrs-start title = 'GetV1PageLikes Beispiel'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | Wenn gesetzt, werden die Benutzer zurückgegeben, denen die Seite gefallen hat (Avatare und Benutzernamen). Nur \"public\" wird akzeptiert, wodurch private Profile ausgeschlossen werden. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.GetV1PageLikes(context.Background(), tenantId).UrlId(urlId).Sso(sso).IncludeUserInfo(includeUserInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.GetV1PageLikes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetV1PageLikes`: GetV1PageLikes
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.GetV1PageLikes`: %v\n", resp)
}
[inline-code-end]