Покреће пакетни посао који поништава сваку миграцију из једног migrate-pages посла, од најновије ка најстаријој. Доступно 90 дана.
Записи измењени од миграције се не дирају, тако да каснија измена никада неће бити преписана.
Питајте GET /api/v1/batch-jobs/{batchJobId} за бројеве враћених/прескочених ставки.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| undoId | string | path | Да |  |

## Одговор

Враћа: `QueuePageMigrationJobAPIResponse`

## Пример

[inline-code-attrs-start title = 'undoPageMigrations пример'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Конфигуриши API кључ ауторизацију: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// одкоментариши испод да подесиш префикс (нпр. Bearer) за API кључ, ако је потребно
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