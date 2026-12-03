Schrijft een URL in voor een commentaargebeurtenis (REST hook subscribe). Als dezelfde URL opnieuw wordt ingeschreven voor dezelfde gebeurtenis en hetzelfde domein, wordt de bestaande inschrijving geretourneerd. Leveringen zijn ondertekend met HMAC, zie de webhooks gids; de legacy `token` header wordt nooit verzonden naar API-inschrijvingen.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Antwoord

Retourneert: `CreateWebhookResponse`

## Voorbeeld

[inline-code-attrs-start title = 'createWebhook Voorbeeld'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final createWebhookParams = CreateWebhookParams(); // CreateWebhookParams | 

try {
    final result = api_instance.createWebhook(tenantId, createWebhookParams);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createWebhook: $e\n');
}
[inline-code-end]