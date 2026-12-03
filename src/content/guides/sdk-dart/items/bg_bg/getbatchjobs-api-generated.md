Пакетните задачи на наемателя (импорти, експорти, миграции на страници...), най-новите първо.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| type | string | query | Не | Само задачи от този тип, например migrate-pages. |
| status | string | query | Не | Само задачи в този статус: requested, running, success или failed. |
| skip | integer | query | Не | Колко задачи да се пропуснат, за странициране. |

## Отговор

Връща: `GetBatchJobsAPIResponse`

## Пример

[inline-code-attrs-start title = 'Пример за getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Само задачи от този тип, например migrate-pages.
final status = status_example; // String | Само задачи в този статус: requested, running, success или failed.
final skip = 56; // int | Колко задачи да се пропуснат, за странициране.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]