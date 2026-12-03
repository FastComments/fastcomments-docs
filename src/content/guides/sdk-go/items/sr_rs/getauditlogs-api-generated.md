## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Тенант за који се читају ревизијски логови. |
| limit | integer | query | Не | Колико логова вратити. Максимум 10000, подразумевано 1000. |
| skip | integer | query | Не | Колико логова прескочити, за пагинацију. |
| order | string | query | Не | Смер сортирања по времену догађаја. Подразумевано DESC (најновији прво). |
| after | integer | query | Не |  |
| before | integer | query | Не |  |
| username | string | query | Не | Вратити само догађаје које је извршио овај корисник. |
| ip | string | query | Не | Вратити само догађаје са ове IP адресе. |
| crudType | string | query | Не | Вратити само догађаје овог типа: c, r, u, d или login. |
| resourceName | string | query | Не | Вратити само догађаје за овај ресурс, нпр. User или Moderator. |
| targetId | string | query | Не | Вратити само догађаје чији погођени објекат има овај id. |
| target | string | query | Не | Подударање подниза без разликовања великих и малих слова на ознаки погођеног објекта, нпр. корисничко име или имејл. |
| includeManagedTenants | boolean | query | Не | Вратити и догађаје из тенаната којима овај тенант управља. |

## Одговор

Враћа: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Пример

[inline-code-attrs-start title = 'GetAuditLogs пример'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Тенант за који се читају ревизијски логови.
	limit := int32(56) // int32 | Колико логова вратити. Максимум 10000, подразумевано 1000. (optional)
	skip := int32(56) // int32 | Колико логова прескочити, за пагинацију. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Смер сортирања по времену догађаја. Подразумевано DESC (најновији прво). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Вратити само догађаје које је извршио овај корисник. (optional)
	ip := "ip_example" // string | Вратити само догађаје са ове IP адресе. (optional)
	crudType := "crudType_example" // string | Вратити само догађаје овог типа: c, r, u, d или login. (optional)
	resourceName := "resourceName_example" // string | Вратити само догађаје за овај ресурс, нпр. User или Moderator. (optional)
	targetId := "targetId_example" // string | Вратити само догађаје чији погођени објекат има овај id. (optional)
	target := "target_example" // string | Подударање подниза без разликовања великих и малих слова на ознаки погођеног објекта, нпр. корисничко име или имејл. (optional)
	includeManagedTenants := true // bool | Вратити и догађаје из тенаната којима овај тенант управља. (optional)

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