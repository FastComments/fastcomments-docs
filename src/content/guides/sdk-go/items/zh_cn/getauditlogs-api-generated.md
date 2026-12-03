## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要读取审计日志的租户。 |
| limit | integer | query | 否 | 返回多少条日志。最大 10000，默认 1000。 |
| skip | integer | query | 否 | 跳过多少条日志，用于分页。 |
| order | string | query | 否 | 事件时间的排序方向。默认为 DESC（最新在前）。 |
| after | integer | query | 否 |  |
| before | integer | query | 否 |  |
| username | string | query | 否 | 仅返回由该用户名执行的事件。 |
| ip | string | query | 否 | 仅返回来自该 IP 地址的事件。 |
| crudType | string | query | 否 | 仅返回该类型的事件：c、r、u、d 或 login。 |
| resourceName | string | query | 否 | 仅返回该资源的事件，例如 User 或 Moderator。 |
| targetId | string | query | 否 | 仅返回受影响对象具有此 id 的事件。 |
| target | string | query | 否 | 对受影响对象的标签（例如用户名或邮箱）进行不区分大小写的子字符串匹配。 |
| includeManagedTenants | boolean | query | 否 | 同时返回该租户所管理的租户的事件。 |

## 响应

返回：[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## 示例

[inline-code-attrs-start title = 'GetAuditLogs 示例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | 要读取审计日志的租户。
	limit := int32(56) // int32 | 返回多少条日志。最大 10000，默认 1000。(optional)
	skip := int32(56) // int32 | 跳过多少条日志，用于分页。(optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | 事件时间的排序方向。默认为 DESC（最新在前）。(optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | 仅返回由该用户名执行的事件。(optional)
	ip := "ip_example" // string | 仅返回来自该 IP 地址的事件。(optional)
	crudType := "crudType_example" // string | 仅返回该类型的事件：c、r、u、d 或 login。(optional)
	resourceName := "resourceName_example" // string | 仅返回该资源的事件，例如 User 或 Moderator。(optional)
	targetId := "targetId_example" // string | 仅返回受影响对象具有此 id 的事件。(optional)
	target := "target_example" // string | 对受影响对象的标签（例如用户名或邮箱）进行不区分大小写的子字符串匹配。(optional)
	includeManagedTenants := true // bool | 同时返回该租户所管理的租户的事件。(optional)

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