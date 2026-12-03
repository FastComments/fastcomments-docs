## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так | Орендар, для якого зчитувати журнали аудиту. |
| limit | integer | query | Ні | Скільки записів журналу повернути. Максимум 10000, за замовчуванням 1000. |
| skip | integer | query | Ні | Скільки записів пропустити, для посторінкового перегляду. |
| order | string | query | Ні | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші). |
| after | integer | query | Ні |  |
| before | integer | query | Ні |  |
| username | string | query | Ні | Повертати лише події, виконані цим іменем користувача. |
| ip | string | query | Ні | Повертати лише події з цієї IP-адреси. |
| crudType | string | query | Ні | Повертати лише події цього типу: c, r, u, d або login. |
| resourceName | string | query | Ні | Повертати лише події для цього ресурсу, напр. User або Moderator. |
| targetId | string | query | Ні | Повертати лише події, об'єкт впливу яких має цей id. |
| target | string | query | Ні | Пошук підрядка без урахування регістру в мітці об'єкта впливу, напр. ім'я користувача або email. |
| includeManagedTenants | boolean | query | Ні | Також повертати події з орендарів, якими керує цей орендар. |

## Відповідь

Повертає: `GetAuditLogsResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Орендар, для якого зчитувати журнали аудиту.
final limit = 56; // int | Скільки записів журналу повернути. Максимум 10000, за замовчуванням 1000.
final skip = 56; // int | Скільки записів пропустити, для посторінкового перегляду.
final order = ; // SORTDIR | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Повертати лише події, виконані цим іменем користувача.
final ip = ip_example; // String | Повертати лише події з цієї IP-адреси.
final crudType = crudType_example; // String | Повертати лише події цього типу: c, r, u, d або login.
final resourceName = resourceName_example; // String | Повертати лише події для цього ресурсу, напр. User або Moderator.
final targetId = targetId_example; // String | Повертати лише події, об'єкт впливу яких має цей id.
final target = target_example; // String | Пошук підрядка без урахування регістру в мітці об'єкта впливу, напр. ім'я користувача або email.
final includeManagedTenants = true; // bool | Також повертати події з орендарів, якими керує цей орендар.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]