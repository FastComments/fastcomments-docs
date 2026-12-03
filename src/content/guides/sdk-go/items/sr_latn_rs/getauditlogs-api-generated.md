## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Tenant za koji se čitaju audit logovi. |
| limit | integer | query | Ne | Koliko logova vratiti. Maksimum 10000, podrazumevano 1000. |
| skip | integer | query | Ne | Koliko logova preskočiti, za paginaciju. |
| order | string | query | Ne | Smer sortiranja po vremenu događaja. Podrazumevano DESC (prvo najnoviji). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vratiti samo događaje koje je izvršio ovaj korisnik. |
| ip | string | query | Ne | Vratiti samo događaje sa ove IP adrese. |
| crudType | string | query | Ne | Vratiti samo događaje ovog tipa: c, r, u, d ili login. |
| resourceName | string | query | Ne | Vratiti samo događaje za ovaj resurs, npr. User ili Moderator. |
| targetId | string | query | Ne | Vratiti samo događaje čiji pogođeni objekat ima ovaj id. |
| target | string | query | Ne | Pretraga podniza bez razlikovanja velikih i malih slova na oznaci pogođenog objekta, npr. korisničko ime ili email. |
| includeManagedTenants | boolean | query | Ne | Takođe vratiti događaje iz tenanta koje ovaj tenant upravlja. |

## Odgovor

Vraća: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Primer

[inline-code-attrs-start title = 'GetAuditLogs primer'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Tenant za koji se čitaju audit logovi.
	limit := int32(56) // int32 | Koliko logova vratiti. Maksimum 10000, podrazumevano 1000. (optional)
	skip := int32(56) // int32 | Koliko logova preskočiti, za paginaciju. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Smer sortiranja po vremenu događaja. Podrazumevano DESC (prvo najnoviji). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Vratiti samo događaje koje je izvršio ovaj korisnik. (optional)
	ip := "ip_example" // string | Vratiti samo događaje sa ove IP adrese. (optional)
	crudType := "crudType_example" // string | Vratiti samo događaje ovog tipa: c, r, u, d ili login. (optional)
	resourceName := "resourceName_example" // string | Vratiti samo događaje za ovaj resurs, npr. User ili Moderator. (optional)
	targetId := "targetId_example" // string | Vratiti samo događaje čiji pogođeni objekat ima ovaj id. (optional)
	target := "target_example" // string | Pretraga podniza bez razlikovanja velikih i malih slova na oznaci pogođenog objekta, npr. korisničko ime ili email. (optional)
	includeManagedTenants := true // bool | Takođe vratiti događaje iz tenanta koje ovaj tenant upravlja. (optional)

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