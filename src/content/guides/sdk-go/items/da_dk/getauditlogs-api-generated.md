## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | Den tenant, der skal læses auditlogs for. |
| limit | integer | query | Nej | Hvor mange logs der skal returneres. Maks. 10000, som standard 1000. |
| skip | integer | query | Nej | Hvor mange logs der skal springes over, til sideinddeling. |
| order | string | query | Nej | Sorteringsretning på hændelsestidspunktet. Som standard DESC (nyeste først). |
| after | integer | query | Nej |  |
| before | integer | query | Nej |  |
| username | string | query | Nej | Returnér kun hændelser udført af dette brugernavn. |
| ip | string | query | Nej | Returnér kun hændelser fra denne IP-adresse. |
| crudType | string | query | Nej | Returnér kun hændelser af denne type: c, r, u, d eller login. |
| resourceName | string | query | Nej | Returnér kun hændelser for denne ressource, f.eks. User eller Moderator. |
| targetId | string | query | Nej | Returnér kun hændelser, hvis berørte objekt har dette id. |
| target | string | query | Nej | Versalfølsom substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail. |
| includeManagedTenants | boolean | query | Nej | Returnér også hændelser fra tenants, som denne tenant administrerer. |

## Svar

Returnerer: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Eksempel

[inline-code-attrs-start title = 'GetAuditLogs Eksempel'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Den tenant, der skal læses auditlogs for.
	limit := int32(56) // int32 | Hvor mange logs der skal returneres. Maks. 10000, som standard 1000. (optional)
	skip := int32(56) // int32 | Hvor mange logs der skal springes over, til sideinddeling. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Sorteringsretning på hændelsestidspunktet. Som standard DESC (nyeste først). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Returnér kun hændelser udført af dette brugernavn. (optional)
	ip := "ip_example" // string | Returnér kun hændelser fra denne IP-adresse. (optional)
	crudType := "crudType_example" // string | Returnér kun hændelser af denne type: c, r, u, d eller login. (optional)
	resourceName := "resourceName_example" // string | Returnér kun hændelser for denne ressource, f.eks. User eller Moderator. (optional)
	targetId := "targetId_example" // string | Returnér kun hændelser, hvis berørte objekt har dette id. (optional)
	target := "target_example" // string | Versalfølsom substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail. (optional)
	includeManagedTenants := true // bool | Returnér også hændelser fra tenants, som denne tenant administrerer. (optional)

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