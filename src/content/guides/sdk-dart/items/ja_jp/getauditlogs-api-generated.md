## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい | 監査ログを読み取る対象のテナント。 |
| limit | integer | query | いいえ | 返すログの件数。最大10000、デフォルトは1000。 |
| skip | integer | query | いいえ | ページングのためにスキップするログの件数。 |
| order | string | query | いいえ | イベント時刻のソート方向。デフォルトはDESC（新しい順）。 |
| after | integer | query | いいえ |  |
| before | integer | query | いいえ |  |
| username | string | query | いいえ | このユーザー名によって実行されたイベントのみを返します。 |
| ip | string | query | いいえ | このIPアドレスからのイベントのみを返します。 |
| crudType | string | query | いいえ | このタイプのイベントのみを返します: c、r、u、d、または login。 |
| resourceName | string | query | いいえ | このリソースのイベントのみを返します。例: User や Moderator。 |
| targetId | string | query | いいえ | 影響を受けたオブジェクトがこのidを持つイベントのみを返します。 |
| target | string | query | いいえ | 影響を受けたオブジェクトのラベル（ユーザー名やメールアドレスなど）に対する大文字小文字を区別しない部分一致。 |
| includeManagedTenants | boolean | query | いいえ | このテナントが管理するテナントのイベントも返します。 |

## レスポンス

戻り値: `GetAuditLogsResponse`

## 例

[inline-code-attrs-start title = 'getAuditLogs の例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 監査ログを読み取る対象のテナント。
final limit = 56; // int | 返すログの件数。最大10000、デフォルトは1000。
final skip = 56; // int | ページングのためにスキップするログの件数。
final order = ; // SORTDIR | イベント時刻のソート方向。デフォルトはDESC（新しい順）。
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | このユーザー名によって実行されたイベントのみを返します。
final ip = ip_example; // String | このIPアドレスからのイベントのみを返します。
final crudType = crudType_example; // String | このタイプのイベントのみを返します: c、r、u、d、または login。
final resourceName = resourceName_example; // String | このリソースのイベントのみを返します。例: User や Moderator。
final targetId = targetId_example; // String | 影響を受けたオブジェクトがこのidを持つイベントのみを返します。
final target = target_example; // String | 影響を受けたオブジェクトのラベル（ユーザー名やメールアドレスなど）に対する大文字小文字を区別しない部分一致。
final includeManagedTenants = true; // bool | このテナントが管理するテナントのイベントも返します。

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]