Пакетні завдання орендаря (імпорти, експорти, міграції сторінок...), від найновіших до найстаріших.

## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| type | string | query | Ні | Лише завдання цього типу, наприклад migrate-pages. |
| status | string | query | Ні | Лише завдання з цим статусом: requested, running, success або failed. |
| skip | integer | query | Ні | Скільки завдань пропустити, для посторінкового перегляду. |

## Відповідь

Повертає: `GetBatchJobsAPIResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Налаштувати авторизацію за API-ключем: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// розкоментуйте нижче, щоб налаштувати префікс (наприклад Bearer) для API-ключа, за потреби
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Лише завдання цього типу, наприклад migrate-pages.
final status = status_example; // String | Лише завдання з цим статусом: requested, running, success або failed.
final skip = 56; // int | Скільки завдань пропустити, для посторінкового перегляду.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]