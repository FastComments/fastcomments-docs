## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | Der Tenant, für den Audit-Logs gelesen werden sollen. |
| limit | integer | query | Nein | Wie viele Logs zurückgegeben werden sollen. Maximal 10000, Standardwert 1000. |
| skip | integer | query | Nein | Wie viele Logs übersprungen werden sollen, für die Paginierung. |
| order | string | query | Nein | Sortierrichtung nach der Ereigniszeit. Standardwert ist DESC (neueste zuerst). |
| after | integer | query | Nein |  |
| before | integer | query | Nein |  |
| username | string | query | Nein | Nur Ereignisse zurückgeben, die von diesem Benutzernamen durchgeführt wurden. |
| ip | string | query | Nein | Nur Ereignisse von dieser IP-Adresse zurückgeben. |
| crudType | string | query | Nein | Nur Ereignisse dieses Typs zurückgeben: c, r, u, d oder login. |
| resourceName | string | query | Nein | Nur Ereignisse für diese Ressource zurückgeben, z. B. User oder Moderator. |
| targetId | string | query | Nein | Nur Ereignisse zurückgeben, deren betroffenes Objekt diese ID hat. |
| target | string | query | Nein | Groß-/Kleinschreibungsunabhängige Teilzeichenfolgenübereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail. |
| includeManagedTenants | boolean | query | Nein | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet. |

## Antwort

Gibt zurück: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Beispiel

[inline-code-attrs-start title = 'GetAuditLogs Beispiel'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Der Tenant, für den Audit-Logs gelesen werden sollen.
	limit := int32(56) // int32 | Wie viele Logs zurückgegeben werden sollen. Maximal 10000, Standardwert 1000. (optional)
	skip := int32(56) // int32 | Wie viele Logs übersprungen werden sollen, für die Paginierung. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Sortierrichtung nach der Ereigniszeit. Standardwert ist DESC (neueste zuerst). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Nur Ereignisse zurückgeben, die von diesem Benutzernamen durchgeführt wurden. (optional)
	ip := "ip_example" // string | Nur Ereignisse von dieser IP-Adresse zurückgeben. (optional)
	crudType := "crudType_example" // string | Nur Ereignisse dieses Typs zurückgeben: c, r, u, d oder login. (optional)
	resourceName := "resourceName_example" // string | Nur Ereignisse für diese Ressource zurückgeben, z. B. User oder Moderator. (optional)
	targetId := "targetId_example" // string | Nur Ereignisse zurückgeben, deren betroffenes Objekt diese ID hat. (optional)
	target := "target_example" // string | Groß-/Kleinschreibungsunabhängige Teilzeichenfolgenübereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail. (optional)
	includeManagedTenants := true // bool | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet. (optional)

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