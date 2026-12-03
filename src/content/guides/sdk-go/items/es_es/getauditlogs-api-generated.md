## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí | El tenant del que se leerán los registros de auditoría. |
| limit | integer | query | No | Cuántos registros devolver. Máximo 10000, por defecto 1000. |
| skip | integer | query | No | Cuántos registros omitir, para paginación. |
| order | string | query | No | Dirección de ordenación por la hora del evento. Por defecto DESC (más recientes primero). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Devolver solo los eventos realizados por este nombre de usuario. |
| ip | string | query | No | Devolver solo los eventos de esta dirección IP. |
| crudType | string | query | No | Devolver solo los eventos de este tipo: c, r, u, d o login. |
| resourceName | string | query | No | Devolver solo los eventos de este recurso, p. ej. User o Moderator. |
| targetId | string | query | No | Devolver solo los eventos cuyo objeto afectado tenga este id. |
| target | string | query | No | Coincidencia de subcadena sin distinción de mayúsculas en la etiqueta del objeto afectado, p. ej. un nombre de usuario o correo electrónico. |
| includeManagedTenants | boolean | query | No | Devolver también los eventos de los tenants que este tenant gestiona. |

## Respuesta

Devuelve: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | El tenant del que se leerán los registros de auditoría.
	limit := int32(56) // int32 | Cuántos registros devolver. Máximo 10000, por defecto 1000. (opcional)
	skip := int32(56) // int32 | Cuántos registros omitir, para paginación. (opcional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Dirección de ordenación por la hora del evento. Por defecto DESC (más recientes primero). (opcional)
	after := int64(789) // int64 |  (opcional)
	before := int64(789) // int64 |  (opcional)
	username := "username_example" // string | Devolver solo los eventos realizados por este nombre de usuario. (opcional)
	ip := "ip_example" // string | Devolver solo los eventos de esta dirección IP. (opcional)
	crudType := "crudType_example" // string | Devolver solo los eventos de este tipo: c, r, u, d o login. (opcional)
	resourceName := "resourceName_example" // string | Devolver solo los eventos de este recurso, p. ej. User o Moderator. (opcional)
	targetId := "targetId_example" // string | Devolver solo los eventos cuyo objeto afectado tenga este id. (opcional)
	target := "target_example" // string | Coincidencia de subcadena sin distinción de mayúsculas en la etiqueta del objeto afectado, p. ej. un nombre de usuario o correo electrónico. (opcional)
	includeManagedTenants := true // bool | Devolver también los eventos de los tenants que este tenant gestiona. (opcional)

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