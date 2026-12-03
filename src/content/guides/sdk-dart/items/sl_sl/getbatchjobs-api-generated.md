Paketna opravila najemnika (uvozi, izvozi, migracije strani ...), najnovejša najprej.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| type | string | query | Ne | Samo opravila te vrste, na primer migrate-pages. |
| status | string | query | Ne | Samo opravila s tem statusom: requested, running, success ali failed. |
| skip | integer | query | Ne | Koliko opravil preskočiti, za straničenje. |

## Odgovor

Vrne: `GetBatchJobsAPIResponse`

## Primer

[inline-code-attrs-start title = 'Primer getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Samo opravila te vrste, na primer migrate-pages.
final status = status_example; // String | Samo opravila s tem statusom: requested, running, success ali failed.
final skip = 56; // int | Koliko opravil preskočiti, za straničenje.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]