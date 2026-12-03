## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui | Le tenant pour lequel lire les journaux d'audit. |
| limit | integer | query | Non | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut. |
| skip | integer | query | Non | Nombre de journaux à ignorer, pour la pagination. |
| order | string | query | Non | Sens de tri sur l'heure de l'événement. DESC par défaut (du plus récent au plus ancien). |
| after | integer | query | Non |  |
| before | integer | query | Non |  |
| username | string | query | Non | Renvoyer uniquement les événements effectués par ce nom d'utilisateur. |
| ip | string | query | Non | Renvoyer uniquement les événements provenant de cette adresse IP. |
| crudType | string | query | Non | Renvoyer uniquement les événements de ce type : c, r, u, d ou login. |
| resourceName | string | query | Non | Renvoyer uniquement les événements pour cette ressource, par exemple User ou Moderator. |
| targetId | string | query | Non | Renvoyer uniquement les événements dont l'objet affecté a cet identifiant. |
| target | string | query | Non | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par exemple un nom d'utilisateur ou un e-mail. |
| includeManagedTenants | boolean | query | Non | Renvoyer également les événements des tenants gérés par ce tenant. |

## Réponse

Renvoie : [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Exemple

[inline-code-attrs-start title = 'Exemple GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Le tenant pour lequel lire les journaux d'audit.
	limit := int32(56) // int32 | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut. (optional)
	skip := int32(56) // int32 | Nombre de journaux à ignorer, pour la pagination. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Sens de tri sur l'heure de l'événement. DESC par défaut (du plus récent au plus ancien). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Renvoyer uniquement les événements effectués par ce nom d'utilisateur. (optional)
	ip := "ip_example" // string | Renvoyer uniquement les événements provenant de cette adresse IP. (optional)
	crudType := "crudType_example" // string | Renvoyer uniquement les événements de ce type : c, r, u, d ou login. (optional)
	resourceName := "resourceName_example" // string | Renvoyer uniquement les événements pour cette ressource, par exemple User ou Moderator. (optional)
	targetId := "targetId_example" // string | Renvoyer uniquement les événements dont l'objet affecté a cet identifiant. (optional)
	target := "target_example" // string | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par exemple un nom d'utilisateur ou un e-mail. (optional)
	includeManagedTenants := true // bool | Renvoyer également les événements des tenants gérés par ce tenant. (optional)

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