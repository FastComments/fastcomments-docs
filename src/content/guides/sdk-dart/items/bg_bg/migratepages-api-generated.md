Подрежда пакетна задача, която премества коментари, страници и свързани записи от един urlId или домейн към друг.
Миграциите по "urlId" съвпадат само с точния urlId. Миграциите по "domain" търсят/заместват стойността във всеки urlId и url.
Анкетирайте GET /api/v1/batch-jobs/{batchJobId}: когато приключи, съдържа резултати за всяка миграция и undoId.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Отговор

Връща: `QueuePageMigrationJobAPIResponse`

## Пример

[inline-code-attrs-start title = 'Пример за migratePages'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// разкоментирайте по-долу, за да настроите префикс (напр. Bearer) за API ключ, ако е необходимо
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final migrateAPIPagesData = MigrateAPIPagesData(); // MigrateAPIPagesData | 

try {
    final result = api_instance.migratePages(tenantId, migrateAPIPagesData);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->migratePages: $e\n');
}
[inline-code-end]