## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい | 監査ログを読み取るテナント。 |
| limit | integer | query | いいえ | 返すログの件数。最大10000、デフォルトは1000。 |
| skip | integer | query | いいえ | ページングのためにスキップするログの件数。 |
| order | string | query | いいえ | イベント時刻のソート方向。デフォルトはDESC(新しい順)。 |
| after | integer | query | いいえ |  |
| before | integer | query | いいえ |  |
| username | string | query | いいえ | このユーザー名によって実行されたイベントのみを返します。 |
| ip | string | query | いいえ | このIPアドレスからのイベントのみを返します。 |
| crudType | string | query | いいえ | この種類のイベントのみを返します: c、r、u、d、または login。 |
| resourceName | string | query | いいえ | このリソース(例: User や Moderator)のイベントのみを返します。 |
| targetId | string | query | いいえ | 影響を受けたオブジェクトがこのidを持つイベントのみを返します。 |
| target | string | query | いいえ | 影響を受けたオブジェクトのラベル(ユーザー名やメールアドレスなど)に対する大文字小文字を区別しない部分一致。 |
| includeManagedTenants | boolean | query | いいえ | このテナントが管理するテナントのイベントも返します。 |

## レスポンス

戻り値: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## 例

[inline-code-attrs-start title = 'GetAuditLogs の例'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | 監査ログを読み取るテナント。
	limit := int32(56) // int32 | 返すログの件数。最大10000、デフォルトは1000。 (optional)
	skip := int32(56) // int32 | ページングのためにスキップするログの件数。 (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | イベント時刻のソート方向。デフォルトはDESC(新しい順)。 (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | このユーザー名によって実行されたイベントのみを返します。 (optional)
	ip := "ip_example" // string | このIPアドレスからのイベントのみを返します。 (optional)
	crudType := "crudType_example" // string | この種類のイベントのみを返します: c、r、u、d、または login。 (optional)
	resourceName := "resourceName_example" // string | このリソース(例: User や Moderator)のイベントのみを返します。 (optional)
	targetId := "targetId_example" // string | 影響を受けたオブジェクトがこのidを持つイベントのみを返します。 (optional)
	target := "target_example" // string | 影響を受けたオブジェクトのラベル(ユーザー名やメールアドレスなど)に対する大文字小文字を区別しない部分一致。 (optional)
	includeManagedTenants := true // bool | このテナントが管理するテナントのイベントも返します。 (optional)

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