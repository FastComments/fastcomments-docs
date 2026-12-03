## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Najemnik, za katerega želimo prebrati revizijske dnevnike. |
| limit | integer | query | Ne | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000. |
| skip | integer | query | Ne | Koliko dnevnikov preskočiti, za stranje. |
| order | string | query | Ne | Smer sortiranja po času dogodka. Privzeto DESC (najnovejši najprej). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vrni samo dogodke, ki jih je izvedel ta uporabnik. |
| ip | string | query | Ne | Vrni samo dogodke s tega IP naslova. |
| crudType | string | query | Ne | Vrni samo dogodke te vrste: c, r, u, d ali login. |
| resourceName | string | query | Ne | Vrni samo dogodke za ta vir, npr. User ali Moderator. |
| targetId | string | query | Ne | Vrni samo dogodke, kjer ima prizadeti objekt ta id. |
| target | string | query | Ne | Iskanje podniza neodvisno od velikosti črk v oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta. |
| includeManagedTenants | boolean | query | Ne | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja. |

## Odgovor

Vrne: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Primer

[inline-code-attrs-start title = 'Primer GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Najemnik, za katerega želimo prebrati revizijske dnevnike.
	limit := int32(56) // int32 | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000. (optional)
	skip := int32(56) // int32 | Koliko dnevnikov preskočiti, za stranje. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Smer sortiranja po času dogodka. Privzeto DESC (najnovejši najprej). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Vrni samo dogodke, ki jih je izvedel ta uporabnik. (optional)
	ip := "ip_example" // string | Vrni samo dogodke s tega IP naslova. (optional)
	crudType := "crudType_example" // string | Vrni samo dogodke te vrste: c, r, u, d ali login. (optional)
	resourceName := "resourceName_example" // string | Vrni samo dogodke za ta vir, npr. User ali Moderator. (optional)
	targetId := "targetId_example" // string | Vrni samo dogodke, kjer ima prizadeti objekt ta id. (optional)
	target := "target_example" // string | Iskanje podniza neodvisno od velikosti črk v oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta. (optional)
	includeManagedTenants := true // bool | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja. (optional)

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