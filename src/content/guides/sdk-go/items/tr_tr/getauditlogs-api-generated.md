## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet | Denetim kayıtlarının okunacağı kiracı (tenant). |
| limit | integer | query | Hayır | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000. |
| skip | integer | query | Hayır | Sayfalama için kaç kayıt atlanacak. |
| order | string | query | Hayır | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeniden eskiye). |
| after | integer | query | Hayır |  |
| before | integer | query | Hayır |  |
| username | string | query | Hayır | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndürür. |
| ip | string | query | Hayır | Yalnızca bu IP adresinden gelen olayları döndürür. |
| crudType | string | query | Hayır | Yalnızca bu türdeki olayları döndürür: c, r, u, d veya login. |
| resourceName | string | query | Hayır | Yalnızca bu kaynakla ilgili olayları döndürür, örn. User veya Moderator. |
| targetId | string | query | Hayır | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndürür. |
| target | string | query | Hayır | Etkilenen nesnenin etiketi üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta. |
| includeManagedTenants | boolean | query | Hayır | Bu kiracının yönettiği kiracılardaki olayları da döndürür. |

## Yanıt

Döndürür: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Örnek

[inline-code-attrs-start title = 'GetAuditLogs Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Denetim kayıtlarının okunacağı kiracı (tenant).
	limit := int32(56) // int32 | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000. (optional)
	skip := int32(56) // int32 | Sayfalama için kaç kayıt atlanacak. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeniden eskiye). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndürür. (optional)
	ip := "ip_example" // string | Yalnızca bu IP adresinden gelen olayları döndürür. (optional)
	crudType := "crudType_example" // string | Yalnızca bu türdeki olayları döndürür: c, r, u, d veya login. (optional)
	resourceName := "resourceName_example" // string | Yalnızca bu kaynakla ilgili olayları döndürür, örn. User veya Moderator. (optional)
	targetId := "targetId_example" // string | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndürür. (optional)
	target := "target_example" // string | Etkilenen nesnenin etiketi üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta. (optional)
	includeManagedTenants := true // bool | Bu kiracının yönettiği kiracılardaki olayları da döndürür. (optional)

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