## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要讀取稽核日誌的租戶。 |
| limit | integer | query | 否 | 要返回多少筆日誌。最大 10000,預設為 1000。 |
| skip | integer | query | 否 | 要跳過多少筆日誌,用於分頁。 |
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

返回:`GetAuditLogsResponse`

## 範例

[inline-code-attrs-start title = 'getAuditLogs 範例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 要讀取稽核日誌的租戶。
final limit = 56; // int | 要返回多少筆日誌。最大 10000,預設為 1000。
final skip = 56; // int | 要跳過多少筆日誌,用於分頁。
final order = ; // SORTDIR | 事件時間的排序方向。預設為 DESC(最新的在前)。
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | 僅返回由此使用者名稱執行的事件。
final ip = ip_example; // String | 僅返回來自此 IP 位址的事件。
final crudType = crudType_example; // String | 僅返回此類型的事件:c、r、u、d 或 login。
final resourceName = resourceName_example; // String | 僅返回此資源的事件,例如 User 或 Moderator。
final targetId = targetId_example; // String | 僅返回受影響物件具有此 id 的事件。
final target = target_example; // String | 對受影響物件的標籤進行不區分大小寫的子字串比對,例如使用者名稱或電子郵件。
final includeManagedTenants = true; // bool | 同時返回此租戶所管理的租戶的事件。

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]