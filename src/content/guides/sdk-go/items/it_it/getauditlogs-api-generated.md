## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì | Il tenant per cui leggere i log di audit. |
| limit | integer | query | No | Quanti log restituire. Massimo 10000, predefinito 1000. |
| skip | integer | query | No | Quanti log saltare, per la paginazione. |
| order | string | query | No | Direzione di ordinamento sull'ora dell'evento. Predefinito DESC (dal più recente). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Restituisce solo gli eventi eseguiti da questo nome utente. |
| ip | string | query | No | Restituisce solo gli eventi provenienti da questo indirizzo IP. |
| crudType | string | query | No | Restituisce solo gli eventi di questo tipo: c, r, u, d o login. |
| resourceName | string | query | No | Restituisce solo gli eventi per questa risorsa, ad es. User o Moderator. |
| targetId | string | query | No | Restituisce solo gli eventi il cui oggetto interessato ha questo id. |
| target | string | query | No | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email. |
| includeManagedTenants | boolean | query | No | Restituisce anche gli eventi dei tenant gestiti da questo tenant. |

## Risposta

Restituisce: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Esempio

[inline-code-attrs-start title = 'Esempio di GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Il tenant per cui leggere i log di audit.
	limit := int32(56) // int32 | Quanti log restituire. Massimo 10000, predefinito 1000. (opzionale)
	skip := int32(56) // int32 | Quanti log saltare, per la paginazione. (opzionale)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Direzione di ordinamento sull'ora dell'evento. Predefinito DESC (dal più recente). (opzionale)
	after := int64(789) // int64 |  (opzionale)
	before := int64(789) // int64 |  (opzionale)
	username := "username_example" // string | Restituisce solo gli eventi eseguiti da questo nome utente. (opzionale)
	ip := "ip_example" // string | Restituisce solo gli eventi provenienti da questo indirizzo IP. (opzionale)
	crudType := "crudType_example" // string | Restituisce solo gli eventi di questo tipo: c, r, u, d o login. (opzionale)
	resourceName := "resourceName_example" // string | Restituisce solo gli eventi per questa risorsa, ad es. User o Moderator. (opzionale)
	targetId := "targetId_example" // string | Restituisce solo gli eventi il cui oggetto interessato ha questo id. (opzionale)
	target := "target_example" // string | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email. (opzionale)
	includeManagedTenants := true // bool | Restituisce anche gli eventi dei tenant gestiti da questo tenant. (opzionale)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetAuditLogs(context.Background()).TenantId(tenantId).Limit(limit).Skip(skip).Order(order).After(after).Before(before).Username(username).Ip(ip).CrudType(crudType).ResourceName(resourceName).TargetId(targetId).Target(target).IncludeManagedTenants(includeManagedTenants).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetAuditLogs``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAuditLogs`: GetAuditLogsResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetAuditLogs`: %v\n", resp)
}
[inline-code-end]