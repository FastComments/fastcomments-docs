Ставить у чергу пакетне завдання, яке переміщує коментарі, сторінки та пов'язані записи з одного urlId або домену на інший.
Міграції "urlId" збігаються лише з точним urlId. Міграції "domain" виконують пошук/заміну значення в кожному urlId та url.
Опитуйте GET /api/v1/batch-jobs/{batchJobId}: коли завдання завершено, воно містить результати кожної міграції та undoId.

## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |

## Відповідь

Повертає: `QueuePageMigrationJobAPIResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад migratePages'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Налаштуйте авторизацію за ключем API: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// розкоментуйте нижче, щоб налаштувати префікс (наприклад, Bearer) для ключа API, якщо потрібно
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