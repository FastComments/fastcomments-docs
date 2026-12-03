## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Арендатор, для которого читаются журналы аудита. |
| limit | integer | query | Нет | Сколько записей журнала вернуть. Максимум 10000, по умолчанию 1000. |
| skip | integer | query | Нет | Сколько записей пропустить, для постраничного вывода. |
| order | string | query | Нет | Направление сортировки по времени события. По умолчанию DESC (сначала новые). |
| after | integer | query | Нет |  |
| before | integer | query | Нет |  |
| username | string | query | Нет | Возвращать только события, выполненные этим именем пользователя. |
| ip | string | query | Нет | Возвращать только события с этого IP-адреса. |
| crudType | string | query | Нет | Возвращать только события этого типа: c, r, u, d или login. |
| resourceName | string | query | Нет | Возвращать только события для этого ресурса, например User или Moderator. |
| targetId | string | query | Нет | Возвращать только события, у которых затронутый объект имеет этот id. |
| target | string | query | Нет | Поиск подстроки без учёта регистра в метке затронутого объекта, например имя пользователя или email. |
| includeManagedTenants | boolean | query | Нет | Также возвращать события от арендаторов, которыми управляет этот арендатор. |

## Ответ

Возвращает: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Пример

[inline-code-attrs-start title = 'Пример GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Арендатор, для которого читаются журналы аудита.
	limit := int32(56) // int32 | Сколько записей журнала вернуть. Максимум 10000, по умолчанию 1000. (optional)
	skip := int32(56) // int32 | Сколько записей пропустить, для постраничного вывода. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Направление сортировки по времени события. По умолчанию DESC (сначала новые). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Возвращать только события, выполненные этим именем пользователя. (optional)
	ip := "ip_example" // string | Возвращать только события с этого IP-адреса. (optional)
	crudType := "crudType_example" // string | Возвращать только события этого типа: c, r, u, d или login. (optional)
	resourceName := "resourceName_example" // string | Возвращать только события для этого ресурса, например User или Moderator. (optional)
	targetId := "targetId_example" // string | Возвращать только события, у которых затронутый объект имеет этот id. (optional)
	target := "target_example" // string | Поиск подстроки без учёта регистра в метке затронутого объекта, например имя пользователя или email. (optional)
	includeManagedTenants := true // bool | Также возвращать события от арендаторов, которыми управляет этот арендатор. (optional)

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