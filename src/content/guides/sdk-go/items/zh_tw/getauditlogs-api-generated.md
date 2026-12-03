## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要讀取稽核日誌的租戶。 |
| limit | integer | query | 否 | 要返回的日誌數量。最大 10000,預設為 1000。 |
| skip | integer | query | 否 | 要跳過的日誌數量,用於分頁。 |
| order | string | query | 否 | 事件時間的排序方向。預設為 DESC(最新的在前)。 |
| after | integer | query | 否 |  |
| before | integer | query | 否 |  |
| username | string | query | 否 | 僅返回由此使用者名稱執行的事件。 |
| ip | string | query | 否 | 僅返回來自此 IP 位址的事件。 |
| crudType | string | query | 否 | 僅返回此類型的事件:c、r、u、d 或 login。 |
| resourceName | string | query | 否 | 僅返回此資源的事件,例如 User 或 Moderator。 |
| targetId | string | query | 否 | 僅返回受影響物件具有此 id 的事件。 |
| target | string | query | 否 | 對受影響物件的標籤進行不區分大小寫的子字串比對,例如使用者名稱或電子郵件。 |
| includeManagedTenants | boolean | query | 否 | 同時返回此租戶所管理的租戶的事件。 |

## 回應

返回:[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## 範例

[inline-code-attrs-start title = 'GetAuditLogs 範例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | 要讀取稽核日誌的租戶。
	limit := int32(56) // int32 | 要返回的日誌數量。最大 10000,預設為 1000。(optional)
	skip := int32(56) // int32 | 要跳過的日誌數量,用於分頁。(optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | 事件時間的排序方向。預設為 DESC(最新的在前)。(optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | 僅返回由此使用者名稱執行的事件。(optional)
	ip := "ip_example" // string | 僅返回來自此 IP 位址的事件。(optional)
	crudType := "crudType_example" // string | 僅返回此類型的事件:c、r、u、d 或 login。(optional)
	resourceName := "resourceName_example" // string | 僅返回此資源的事件,例如 User 或 Moderator。(optional)
	targetId := "targetId_example" // string | 僅返回受影響物件具有此 id 的事件。(optional)
	target := "target_example" // string | 對受影響物件的標籤進行不區分大小寫的子字串比對,例如使用者名稱或電子郵件。(optional)
	includeManagedTenants := true // bool | 同時返回此租戶所管理的租戶的事件。(optional)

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