## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim | O tenant para o qual ler os logs de auditoria. |
| limit | integer | query | Não | Quantos logs retornar. Máximo 10000, padrão 1000. |
| skip | integer | query | Não | Quantos logs pular, para paginação. |
| order | string | query | Não | Direção de ordenação pelo horário do evento. Padrão DESC (mais recentes primeiro). |
| after | integer | query | Não |  |
| before | integer | query | Não |  |
| username | string | query | Não | Retornar apenas eventos realizados por este nome de usuário. |
| ip | string | query | Não | Retornar apenas eventos deste endereço IP. |
| crudType | string | query | Não | Retornar apenas eventos deste tipo: c, r, u, d ou login. |
| resourceName | string | query | Não | Retornar apenas eventos para este recurso, ex. User ou Moderator. |
| targetId | string | query | Não | Retornar apenas eventos cujo objeto afetado tenha este id. |
| target | string | query | Não | Correspondência de substring sem diferenciar maiúsculas/minúsculas no rótulo do objeto afetado, ex. um nome de usuário ou email. |
| includeManagedTenants | boolean | query | Não | Também retornar eventos de tenants gerenciados por este tenant. |

## Resposta

Retorna: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | O tenant para o qual ler os logs de auditoria.
	limit := int32(56) // int32 | Quantos logs retornar. Máximo 10000, padrão 1000. (optional)
	skip := int32(56) // int32 | Quantos logs pular, para paginação. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Direção de ordenação pelo horário do evento. Padrão DESC (mais recentes primeiro). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Retornar apenas eventos realizados por este nome de usuário. (optional)
	ip := "ip_example" // string | Retornar apenas eventos deste endereço IP. (optional)
	crudType := "crudType_example" // string | Retornar apenas eventos deste tipo: c, r, u, d ou login. (optional)
	resourceName := "resourceName_example" // string | Retornar apenas eventos para este recurso, ex. User ou Moderator. (optional)
	targetId := "targetId_example" // string | Retornar apenas eventos cujo objeto afetado tenha este id. (optional)
	target := "target_example" // string | Correspondência de substring sem diferenciar maiúsculas/minúsculas no rótulo do objeto afetado, ex. um nome de usuário ou email. (optional)
	includeManagedTenants := true // bool | Também retornar eventos de tenants gerenciados por este tenant. (optional)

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