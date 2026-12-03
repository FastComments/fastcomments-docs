Nedavni komentari u tačno onom obliku koji koriste webhook isporuke, za izgradnju integracija (na primer Zapier
primer podataka). Svaki događaj isporučuje isti objekat komentara, tako da `event` samo mora biti validan.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| event | string | query | Ne |  |
| limit | number | query | Ne |  |

## Odgovor

Vraća: `GetWebhookSamplePayloadsResponse`

## Primer

[inline-code-attrs-start title = 'getWebhookSamplePayloads Primer'; type = ''; isFunctional = false; inline-code-attrs-end]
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