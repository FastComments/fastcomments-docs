## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Tenant-ът, за който да се прочетат одитните логове. |
| limit | integer | query | Не | Колко лога да се върнат. Максимум 10000, по подразбиране 1000. |
| skip | integer | query | Не | Колко лога да се пропуснат, за странициране. |
| order | string | query | Не | Посока на сортиране по времето на събитието. По подразбиране DESC (първо най-новите). |
| after | integer | query | Не |  |
| before | integer | query | Не |  |
| username | string | query | Не | Да се върнат само събития, извършени от този username. |
| ip | string | query | Не | Да се върнат само събития от този IP адрес. |
| crudType | string | query | Не | Да се върнат само събития от този тип: c, r, u, d или login. |
| resourceName | string | query | Не | Да се върнат само събития за този ресурс, напр. User или Moderator. |
| targetId | string | query | Не | Да се върнат само събития, чийто засегнат обект има този id. |
| target | string | query | Не | Сравнение без отчитане на главни/малки букви на подниз в етикета на засегнатия обект, напр. username или имейл. |
| includeManagedTenants | boolean | query | Не | Да се върнат също събития от tenant-и, които този tenant управлява. |

## Отговор

Връща: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Пример

[inline-code-attrs-start title = 'Пример за GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Tenant-ът, за който да се прочетат одитните логове.
	limit := int32(56) // int32 | Колко лога да се върнат. Максимум 10000, по подразбиране 1000. (optional)
	skip := int32(56) // int32 | Колко лога да се пропуснат, за странициране. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Посока на сортиране по времето на събитието. По подразбиране DESC (първо най-новите). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Да се върнат само събития, извършени от този username. (optional)
	ip := "ip_example" // string | Да се върнат само събития от този IP адрес. (optional)
	crudType := "crudType_example" // string | Да се върнат само събития от този тип: c, r, u, d или login. (optional)
	resourceName := "resourceName_example" // string | Да се върнат само събития за този ресурс, напр. User или Moderator. (optional)
	targetId := "targetId_example" // string | Да се върнат само събития, чийто засегнат обект има този id. (optional)
	target := "target_example" // string | Сравнение без отчитане на главни/малки букви на подниз в етикета на засегнатия обект, напр. username или имейл. (optional)
	includeManagedTenants := true // bool | Да се върнат също събития от tenant-и, които този tenant управлява. (optional)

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