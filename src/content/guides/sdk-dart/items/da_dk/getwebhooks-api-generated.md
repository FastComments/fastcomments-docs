Lister de webhooks, der er konfigureret for tenanten, både rækker administreret via dashboardet og API-abonnementer.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| event | string | query | Nej |  |
| domain | string | query | Nej |  |
| source | string | query | Nej |  |
| skip | number | query | Nej |  |

## Svar

Returnerer: `GetWebhooksResponse`

## Eksempel

[inline-code-attrs-start title = 'getWebhooks Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfigurer API-nøgleautorisation: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final event = ; // WebhookEventName | 
final domain = domain_example; // String | 
final source_ = ; // WebhookSource | 
final skip = 1.2; // double | 

try {
    final result = api_instance.getWebhooks(tenantId, GetWebhooksOptions(event: event, domain: domain, source_: source_, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getWebhooks: $e\n');
}
[inline-code-end]