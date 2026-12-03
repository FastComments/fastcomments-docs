Пакетные задания тенанта (импорты, экспорты, миграции страниц...), сначала самые новые.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| type | string | query | Нет | Только задания этого типа, например migrate-pages. |
| status | string | query | Нет | Только задания в этом статусе: requested, running, success или failed. |
| skip | integer | query | Нет | Сколько заданий пропустить, для пагинации. |

## Ответ

Возвращает: `GetBatchJobsAPIResponse`

## Пример

[inline-code-attrs-start title = 'Пример getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Только задания этого типа, например migrate-pages.
final status = status_example; // String | Только задания в этом статусе: requested, running, success или failed.
final skip = 56; // int | Сколько заданий пропустить, для пагинации.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]