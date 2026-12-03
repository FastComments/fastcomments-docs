## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 | 감사 로그를 읽어올 테넌트입니다. |
| limit | integer | query | 아니요 | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다. |
| skip | integer | query | 아니요 | 페이징을 위해 건너뛸 로그 수입니다. |
| order | string | query | 아니요 | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다. |
| after | integer | query | 아니요 |  |
| before | integer | query | 아니요 |  |
| username | string | query | 아니요 | 이 사용자 이름으로 수행된 이벤트만 반환합니다. |
| ip | string | query | 아니요 | 이 IP 주소에서 발생한 이벤트만 반환합니다. |
| crudType | string | query | 아니요 | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login. |
| resourceName | string | query | 아니요 | 이 리소스에 대한 이벤트만 반환합니다(예: User 또는 Moderator). |
| targetId | string | query | 아니요 | 영향을 받은 객체의 id가 이 값인 이벤트만 반환합니다. |
| target | string | query | 아니요 | 영향을 받은 객체의 레이블(예: 사용자 이름 또는 이메일)에 대해 대소문자를 구분하지 않는 부분 문자열 일치입니다. |
| includeManagedTenants | boolean | query | 아니요 | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다. |

## 응답

반환값: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## 예제

[inline-code-attrs-start title = 'GetAuditLogs 예제'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | 감사 로그를 읽어올 테넌트입니다.
	limit := int32(56) // int32 | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다. (optional)
	skip := int32(56) // int32 | 페이징을 위해 건너뛸 로그 수입니다. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다. (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | 이 사용자 이름으로 수행된 이벤트만 반환합니다. (optional)
	ip := "ip_example" // string | 이 IP 주소에서 발생한 이벤트만 반환합니다. (optional)
	crudType := "crudType_example" // string | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login. (optional)
	resourceName := "resourceName_example" // string | 이 리소스에 대한 이벤트만 반환합니다(예: User 또는 Moderator). (optional)
	targetId := "targetId_example" // string | 영향을 받은 객체의 id가 이 값인 이벤트만 반환합니다. (optional)
	target := "target_example" // string | 영향을 받은 객체의 레이블(예: 사용자 이름 또는 이메일)에 대해 대소문자를 구분하지 않는 부분 문자열 일치입니다. (optional)
	includeManagedTenants := true // bool | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다. (optional)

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