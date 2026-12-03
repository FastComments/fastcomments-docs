Prilagođeni brojevi reakcija za stranicu, opcionalno s korisnicima koji su reagirali.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| urlId | string | query | Da |  |
| includeUserInfo | string | query | Ne | "public" izostavlja korisnike s privatnim profilima, "include-private" ih uključuje. |

## Odgovor

Vraća: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_page_reacts_api_response.go)

## Primjer

[inline-code-attrs-start title = 'Primjer GetPageReacts'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | \"public\" izostavlja korisnike s privatnim profilima, \"include-private\" ih uključuje. (opcionalno)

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