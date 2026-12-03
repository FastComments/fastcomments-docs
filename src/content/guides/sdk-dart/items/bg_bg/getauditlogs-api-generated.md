## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Наставникът (tenant), за който да се прочетат одитните записи. |
| limit | integer | query | Не | Колко записа да се върнат. Максимум 10000, по подразбиране 1000. |
| skip | integer | query | Не | Колко записа да се пропуснат, за странициране. |
| order | string | query | Не | Посока на сортиране по времето на събитието. По подразбиране DESC (първо най-новите). |
| after | integer | query | Не |  |
| before | integer | query | Не |  |
| username | string | query | Не | Да се върнат само събития, извършени от този потребител. |
| ip | string | query | Не | Да се върнат само събития от този IP адрес. |
| crudType | string | query | Не | Да се върнат само събития от този тип: c, r, u, d или login. |
| resourceName | string | query | Не | Да се върнат само събития за този ресурс, напр. User или Moderator. |
| targetId | string | query | Не | Да се върнат само събития, чийто засегнат обект има този идентификатор. |
| target | string | query | Не | Сравнение без отчитане на регистъра на подниз в етикета на засегнатия обект, напр. потребителско име или имейл. |
| includeManagedTenants | boolean | query | Не | Да се върнат също събития от наставници, които този наставник управлява. |

## Отговор

Връща: `GetAuditLogsResponse`

## Пример

[inline-code-attrs-start title = 'Пример за getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Наставникът, за който да се прочетат одитните записи.
final limit = 56; // int | Колко записа да се върнат. Максимум 10000, по подразбиране 1000.
final skip = 56; // int | Колко записа да се пропуснат, за странициране.
final order = ; // SORTDIR | Посока на сортиране по времето на събитието. По подразбиране DESC (първо най-новите).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Да се върнат само събития, извършени от този потребител.
final ip = ip_example; // String | Да се върнат само събития от този IP адрес.
final crudType = crudType_example; // String | Да се върнат само събития от този тип: c, r, u, d или login.
final resourceName = resourceName_example; // String | Да се върнат само събития за този ресурс, напр. User или Moderator.
final targetId = targetId_example; // String | Да се върнат само събития, чийто засегнат обект има този идентификатор.
final target = target_example; // String | Сравнение без отчитане на регистъра на подниз в етикета на засегнатия обект, напр. потребителско име или имейл.
final includeManagedTenants = true; // bool | Да се върнат също събития от наставници, които този наставник управлява.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]