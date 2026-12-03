## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Арендатор (tenant), для которого читаются журналы аудита. |
| limit | integer | query | Нет | Сколько записей журнала вернуть. Максимум 10000, по умолчанию 1000. |
| skip | integer | query | Нет | Сколько записей пропустить, для постраничного вывода. |
| order | string | query | Нет | Направление сортировки по времени события. По умолчанию DESC (сначала новые). |
| after | integer | query | Нет |  |
| before | integer | query | Нет |  |
| username | string | query | Нет | Возвращать только события, выполненные этим именем пользователя. |
| ip | string | query | Нет | Возвращать только события с этого IP-адреса. |
| crudType | string | query | Нет | Возвращать только события этого типа: c, r, u, d или login. |
| resourceName | string | query | Нет | Возвращать только события для этого ресурса, например User или Moderator. |
| targetId | string | query | Нет | Возвращать только события, у которых затронутый объект имеет этот id. |
| target | string | query | Нет | Поиск подстроки без учёта регистра в метке затронутого объекта, например имя пользователя или email. |
| includeManagedTenants | boolean | query | Нет | Также возвращать события от арендаторов, которыми управляет этот арендатор. |

## Ответ

Возвращает: `GetAuditLogsResponse`

## Пример

[inline-code-attrs-start title = 'Пример getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Настройте авторизацию по API-ключу: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// раскомментируйте ниже, чтобы настроить префикс (например Bearer) для API-ключа, если необходимо
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Арендатор, для которого читаются журналы аудита.
final limit = 56; // int | Сколько записей журнала вернуть. Максимум 10000, по умолчанию 1000.
final skip = 56; // int | Сколько записей пропустить, для постраничного вывода.
final order = ; // SORTDIR | Направление сортировки по времени события. По умолчанию DESC (сначала новые).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Возвращать только события, выполненные этим именем пользователя.
final ip = ip_example; // String | Возвращать только события с этого IP-адреса.
final crudType = crudType_example; // String | Возвращать только события этого типа: c, r, u, d или login.
final resourceName = resourceName_example; // String | Возвращать только события для этого ресурса, например User или Moderator.
final targetId = targetId_example; // String | Возвращать только события, у которых затронутый объект имеет этот id.
final target = target_example; // String | Поиск подстроки без учёта регистра в метке затронутого объекта, например имя пользователя или email.
final includeManagedTenants = true; // bool | Также возвращать события от арендаторов, которыми управляет этот арендатор.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]