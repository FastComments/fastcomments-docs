## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sì |  |
| urlId | string | query | Sì |  |
| sso | string | query | No |  |
| includeUserInfo | string | query | No | Se impostato, restituisce gli utenti che hanno messo "mi piace" alla pagina (avatar e nomi utente). Viene accettato solo "public", che omette i profili privati. |

## Risposta

Restituisce: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_v1_page_likes.go)

## Esempio

[inline-code-attrs-start title = 'Esempio di GetV1PageLikes'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	sso := "sso_example" // string |  (opzionale)
	includeUserInfo := openapiclient.PageReactIncludeUserInfo("public") // PageReactIncludeUserInfo | Se impostato, restituisce gli utenti che hanno messo "mi piace" alla pagina (avatar e nomi utente). Viene accettato solo \"public\", che omette i profili privati. (opzionale)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.GetV1PageLikes(context.Background(), tenantId).UrlId(urlId).Sso(sso).IncludeUserInfo(includeUserInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Errore durante la chiamata a `PublicAPI.GetV1PageLikes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Risposta HTTP completa: %v\n", r)
	}
	// risposta da `GetV1PageLikes`: GetV1PageLikes
	fmt.Fprintf(os.Stdout, "Risposta da `PublicAPI.GetV1PageLikes`: %v\n", resp)
}
[inline-code-end]