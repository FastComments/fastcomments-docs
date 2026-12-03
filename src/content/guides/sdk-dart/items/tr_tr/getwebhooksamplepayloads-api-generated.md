Webhook teslimatlarının kullandığı tam biçimde son yorumlar; entegrasyonlar oluşturmak için (örneğin Zapier
örnek verisi). Her olay aynı yorum nesnesini teslim eder, bu nedenle `event` yalnızca geçerli olmak zorundadır.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| event | string | query | Hayır |  |
| limit | number | query | Hayır |  |

## Yanıt

Döndürür: `GetWebhookSamplePayloadsResponse`

## Örnek

[inline-code-attrs-start title = 'getWebhookSamplePayloads Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final event = ; // WebhookEventName | 
final limit = 1.2; // double | 

try {
    final result = api_instance.getWebhookSamplePayloads(tenantId, GetWebhookSamplePayloadsOptions(event: event, limit: limit));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getWebhookSamplePayloads: $e\n');
}
[inline-code-end]