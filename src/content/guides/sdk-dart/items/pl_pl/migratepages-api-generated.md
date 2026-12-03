Kolejkuje zadanie wsadowe, które przenosi komentarze, strony i powiązane rekordy z jednego urlId lub domeny do innego.
Migracje "urlId" dopasowują tylko dokładny urlId. Migracje "domain" znajdują/zamieniają wartość w każdym urlId i url.
Odpytuj GET /api/v1/batch-jobs/{batchJobId}: po zakończeniu zawiera wyniki poszczególnych migracji oraz undoId.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |

## Odpowiedź

Zwraca: `QueuePageMigrationJobAPIResponse`

## Przykład

[inline-code-attrs-start title = 'Przykład migratePages'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Skonfiguruj autoryzację kluczem API: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// odkomentuj poniżej, aby ustawić prefiks (np. Bearer) dla klucza API, jeśli potrzebny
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