## Parameters

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes | The tenant to read audit logs for. |
| limit | integer | query | No | How many logs to return. Max 10000, defaults to 1000. |
| skip | integer | query | No | How many logs to skip, for paging. |
| order | string | query | No | Sort direction on the event time. Defaults to DESC (newest first). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Only return events performed by this username. |
| ip | string | query | No | Only return events from this IP address. |
| crudType | string | query | No | Only return events of this type: c, r, u, d, or login. |
| resourceName | string | query | No | Only return events for this resource, e.g. User or Moderator. |
| targetId | string | query | No | Only return events whose affected object has this id. |
| target | string | query | No | Case-insensitive substring match on the affected object's label, e.g. a username or email. |
| includeManagedTenants | boolean | query | No | Also return events from tenants this tenant manages. |

## Response

Returns: `GetAuditLogsResponse`

## Example

[inline-code-attrs-start title = 'getAuditLogs Example'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | The tenant to read audit logs for.
final limit = 56; // int | How many logs to return. Max 10000, defaults to 1000.
final skip = 56; // int | How many logs to skip, for paging.
final order = ; // SORTDIR | Sort direction on the event time. Defaults to DESC (newest first).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Only return events performed by this username.
final ip = ip_example; // String | Only return events from this IP address.
final crudType = crudType_example; // String | Only return events of this type: c, r, u, d, or login.
final resourceName = resourceName_example; // String | Only return events for this resource, e.g. User or Moderator.
final targetId = targetId_example; // String | Only return events whose affected object has this id.
final target = target_example; // String | Case-insensitive substring match on the affected object's label, e.g. a username or email.
final includeManagedTenants = true; // bool | Also return events from tenants this tenant manages.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]
