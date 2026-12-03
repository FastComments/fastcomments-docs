Lejerens batchjobs (imports, eksporter, sidemigreringer...), nyeste først.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| type | string | query | Nej | Kun jobs af denne type, for eksempel migrate-pages. |
| status | string | query | Nej | Kun jobs med denne status: requested, running, success eller failed. |
| skip | integer | query | Nej | Hvor mange jobs der skal springes over, til sideinddeling. |

## Svar

Returnerer: `GetBatchJobsAPIResponse`

## Eksempel

[inline-code-attrs-start title = 'getBatchJobs Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfigurer API-nøglegodkendelse: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Kun jobs af denne type, for eksempel migrate-pages.
final status = status_example; // String | Kun jobs med denne status: requested, running, success eller failed.
final skip = 56; // int | Hvor mange jobs der skal springes over, til sideinddeling.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]