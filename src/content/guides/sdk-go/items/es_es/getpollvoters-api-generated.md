Quién votó por qué opción. Las encuestas anónimas nunca responden; las encuestas solo para administradores responden únicamente para un administrador o moderador.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|--------|------|-----------|-----------|-------------|
| tenantId | string | path | Sí |  |
| commentId | string | path | Sí |  |
| urlId | string | query | No |  |
| page | integer | query | No |  |
| search | string | query | No |  |
| sso | string | query | No |  |

## Respuesta

Devuelve: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_voter_names_success_response.go)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de GetPollVoters'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	urlId := "urlId_example" // string |  (opcional)
	page := int32(56) // int32 |  (opcional)
	search := "search_example" // string |  (opcional)
	sso := "sso_example" // string |  (opcional)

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