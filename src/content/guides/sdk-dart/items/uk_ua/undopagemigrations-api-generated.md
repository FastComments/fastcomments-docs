Створює пакетне завдання, яке скасовує кожну міграцію з одного завдання migrate-pages, починаючи з найновіших. Доступно протягом 90 днів.
Записи, змінені після міграції, не змінюються, тому пізніше редагування ніколи не буде перезаписано.
Опитуйте GET /api/v1/batch-jobs/{batchJobId}, щоб отримати кількість відновлених/пропущених записів.

## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| undoId | string | path | Так |  |

## Відповідь

Повертає: `QueuePageMigrationJobAPIResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад undoPageMigrations'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final undoId = undoId_example; // String | 

try {
    final result = api_instance.undoPageMigrations(tenantId, undoId);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->undoPageMigrations: $e\n');
}
[inline-code-end]