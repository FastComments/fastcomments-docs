Kiracının toplu işleri (içe aktarmalar, dışa aktarmalar, sayfa geçişleri...), en yeniden eskiye doğru.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| type | string | query | Hayır | Yalnızca bu türdeki işler, örneğin migrate-pages. |
| status | string | query | Hayır | Yalnızca bu durumda olan işler: requested, running, success veya failed. |
| skip | integer | query | Hayır | Sayfalama için atlanacak iş sayısı. |

## Yanıt

Döndürür: `GetBatchJobsAPIResponse`

## Örnek

[inline-code-attrs-start title = 'getBatchJobs Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Yalnızca bu türdeki işler, örneğin migrate-pages.
final status = status_example; // String | Yalnızca bu durumda olan işler: requested, running, success veya failed.
final skip = 56; // int | Sayfalama için atlanacak iş sayısı.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]