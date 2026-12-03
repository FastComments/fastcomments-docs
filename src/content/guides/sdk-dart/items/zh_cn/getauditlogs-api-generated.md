## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要读取审计日志的租户。 |
| limit | integer | query | 否 | 返回多少条日志。最大 10000，默认 1000。 |
| skip | integer | query | 否 | 跳过多少条日志，用于分页。 |
| order | string | query | 否 | 事件时间的排序方向。默认为 DESC（最新优先）。 |
| after | integer | query | 否 |  |
| before | integer | query | 否 |  |
| username | string | query | 否 | 仅返回由该用户名执行的事件。 |
| ip | string | query | 否 | 仅返回来自该 IP 地址的事件。 |
| crudType | string | query | 否 | 仅返回该类型的事件：c、r、u、d 或 login。 |
| resourceName | string | query | 否 | 仅返回该资源的事件，例如 User 或 Moderator。 |
| targetId | string | query | 否 | 仅返回受影响对象具有此 id 的事件。 |
| target | string | query | 否 | 对受影响对象的标签进行不区分大小写的子字符串匹配，例如用户名或电子邮件。 |
| includeManagedTenants | boolean | query | 否 | 同时返回该租户所管理的租户的事件。 |

## 响应

返回：`GetAuditLogsResponse`

## 示例

[inline-code-attrs-start title = 'getAuditLogs 示例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO 配置 API 密钥授权：api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// 如有需要，取消下面的注释以设置 API 密钥的前缀（例如 Bearer）
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 要读取审计日志的租户。
final limit = 56; // int | 返回多少条日志。最大 10000，默认 1000。
final skip = 56; // int | 跳过多少条日志，用于分页。
final order = ; // SORTDIR | 事件时间的排序方向。默认为 DESC（最新优先）。
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | 仅返回由该用户名执行的事件。
final ip = ip_example; // String | 仅返回来自该 IP 地址的事件。
final crudType = crudType_example; // String | 仅返回该类型的事件：c、r、u、d 或 login。
final resourceName = resourceName_example; // String | 仅返回该资源的事件，例如 User 或 Moderator。
final targetId = targetId_example; // String | 仅返回受影响对象具有此 id 的事件。
final target = target_example; // String | 对受影响对象的标签进行不区分大小写的子字符串匹配，例如用户名或电子邮件。
final includeManagedTenants = true; // bool | 同时返回该租户所管理的租户的事件。

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]