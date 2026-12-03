Batch послови закупца (увози, извози, миграције страница...), од најновијих.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| type | string | query | Не | Само послови овог типа, на пример migrate-pages. |
| status | string | query | Не | Само послови у овом статусу: requested, running, success или failed. |
| skip | integer | query | Не | Колико послова прескочити, за пагинацију. |

## Одговор

Враћа: `GetBatchJobsAPIResponse`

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
final type = type_example; // String | Само послови овог типа, на пример migrate-pages.
final status = status_example; // String | Само послови у овом статусу: requested, running, success или failed.
final skip = 56; // int | Колико послова прескочити, за пагинацију.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]