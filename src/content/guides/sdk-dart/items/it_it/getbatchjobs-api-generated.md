I processi batch del tenant (importazioni, esportazioni, migrazioni di pagine...), dal più recente.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| type | string | query | No | Solo i processi di questo tipo, ad esempio migrate-pages. |
| status | string | query | No | Solo i processi con questo stato: requested, running, success o failed. |
| skip | integer | query | No | Quanti processi saltare, per la paginazione. |

## Risposta

Restituisce: `GetBatchJobsAPIResponse`

## Esempio

[inline-code-attrs-start title = 'Esempio di getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Solo i processi di questo tipo, ad esempio migrate-pages.
final status = status_example; // String | Solo i processi con questo stato: requested, running, success o failed.
final skip = 56; // int | Quanti processi saltare, per la paginazione.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]