Zadania wsadowe dzierżawy (importy, eksporty, migracje stron...), od najnowszych.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| type | string | query | Nie | Tylko zadania tego typu, na przykład migrate-pages. |
| status | string | query | Nie | Tylko zadania o tym statusie: requested, running, success lub failed. |
| skip | integer | query | Nie | Ile zadań pominąć, dla stronicowania. |

## Odpowiedź

Zwraca: `GetBatchJobsAPIResponse`

## Przykład

[inline-code-attrs-start title = 'Przykład getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Tylko zadania tego typu, na przykład migrate-pages.
final status = status_example; // String | Tylko zadania o tym statusie: requested, running, success lub failed.
final skip = 56; // int | Ile zadań pominąć, dla stronicowania.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]