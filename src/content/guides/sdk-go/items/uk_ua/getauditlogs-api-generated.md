## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так | Орендар, для якого читати журнали аудиту. |
| limit | integer | query | Ні | Скільки записів журналу повертати. Максимум 10000, за замовчуванням 1000. |
| skip | integer | query | Ні | Скільки записів журналу пропустити, для посторінкового перегляду. |
| order | string | query | Ні | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші). |
| after | integer | query | Ні |  |
| before | integer | query | Ні |  |
| username | string | query | Ні | Повертати лише події, виконані цим іменем користувача. |
| ip | string | query | Ні | Повертати лише події з цієї IP-адреси. |
| crudType | string | query | Ні | Повертати лише події цього типу: c, r, u, d або login. |
| resourceName | string | query | Ні | Повертати лише події для цього ресурсу, напр. User або Moderator. |
| targetId | string | query | Ні | Повертати лише події, об'єкт впливу яких має цей id. |
| target | string | query | Ні | Пошук підрядка без урахування регістру в мітці об'єкта впливу, напр. ім'я користувача або email. |
| includeManagedTenants | boolean | query | Ні | Також повертати події з орендарів, якими керує цей орендар. |

## Відповідь

Повертає: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Приклад

[inline-code-attrs-start title = 'Приклад GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Орендар, для якого читати журнали аудиту.
	limit := int32(56) // int32 | Скільки записів журналу повертати. Максимум 10000, за замовчуванням 1000. (optional)
	skip := int32(56) // int32 | Скільки записів журналу пропустити, для посторінкового перегляду. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Повертати лише події, виконані цим іменем користувача. (optional)
	ip := "ip_example" // string | Повертати лише події з цієї IP-адреси. (optional)
	crudType := "crudType_example" // string | Повертати лише події цього типу: c, r, u, d або login. (optional)
	resourceName := "resourceName_example" // string | Повертати лише події для цього ресурсу, напр. User або Moderator. (optional)
	targetId := "targetId_example" // string | Повертати лише події, об'єкт впливу яких має цей id. (optional)
	target := "target_example" // string | Пошук підрядка без урахування регістру в мітці об'єкта впливу, напр. ім'я користувача або email. (optional)
	includeManagedTenants := true // bool | Також повертати події з орендарів, якими керує цей орендар. (optional)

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