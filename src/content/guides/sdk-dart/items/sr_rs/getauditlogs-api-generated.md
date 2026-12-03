## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Тенант за који се читају ревизијски логови. |
| limit | integer | query | Не | Колико логова вратити. Максимум 10000, подразумевано 1000. |
| skip | integer | query | Не | Колико логова прескочити, за пагинацију. |
| order | string | query | Не | Смер сортирања по времену догађаја. Подразумевано DESC (најновији први). |
| after | integer | query | Не |  |
| before | integer | query | Не |  |
| username | string | query | Не | Врати само догађаје које је извршио овај корисник. |
| ip | string | query | Не | Врати само догађаје са ове IP адресе. |
| crudType | string | query | Не | Врати само догађаје овог типа: c, r, u, d или login. |
| resourceName | string | query | Не | Врати само догађаје за овај ресурс, нпр. User или Moderator. |
| targetId | string | query | Не | Врати само догађаје чији погођени објекат има овај id. |
| target | string | query | Не | Поредња подниске без разликовања великих/малих слова на ознаки погођеног објекта, нпр. корисничко име или имејл. |
| includeManagedTenants | boolean | query | Не | Врати и догађаје из тенанта којима овај тенант управља. |

## Одговор

Враћа: `GetAuditLogsResponse`

## Пример

[inline-code-attrs-start title = 'getAuditLogs пример'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Тенант за који се читају ревизијски логови.
final limit = 56; // int | Колико логова вратити. Максимум 10000, подразумевано 1000.
final skip = 56; // int | Колико логова прескочити, за пагинацију.
final order = ; // SORTDIR | Смер сортирања по времену догађаја. Подразумевано DESC (најновији први).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Врати само догађаје које је извршио овај корисник.
final ip = ip_example; // String | Врати само догађаје са ове IP адресе.
final crudType = crudType_example; // String | Врати само догађаје овог типа: c, r, u, d или login.
final resourceName = resourceName_example; // String | Врати само догађаје за овај ресурс, нпр. User или Moderator.
final targetId = targetId_example; // String | Врати само догађаје чији погођени објекат има овај id.
final target = target_example; // String | Поредња подниске без разликовања великих/малих слова на ознаки погођеног објекта, нпр. корисничко име или имејл.
final includeManagedTenants = true; // bool | Врати и догађаје из тенанта којима овај тенант управља.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]