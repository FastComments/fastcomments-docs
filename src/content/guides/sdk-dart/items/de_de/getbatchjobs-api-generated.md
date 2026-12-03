Die Batch-Jobs des Tenants (Importe, Exporte, Seitenmigrationen...), neueste zuerst.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| type | string | query | Nein | Nur Jobs dieses Typs, z. B. migrate-pages. |
| status | string | query | Nein | Nur Jobs mit diesem Status: requested, running, success oder failed. |
| skip | integer | query | Nein | Wie viele Jobs übersprungen werden sollen, für die Paginierung. |

## Antwort

Gibt zurück: `GetBatchJobsAPIResponse`

## Beispiel

[inline-code-attrs-start title = 'getBatchJobs Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Nur Jobs dieses Typs, z. B. migrate-pages.
final status = status_example; // String | Nur Jobs mit diesem Status: requested, running, success oder failed.
final skip = 56; // int | Wie viele Jobs übersprungen werden sollen, für die Paginierung.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]