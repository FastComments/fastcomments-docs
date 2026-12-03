Neueste Kommentare in genau der Form, wie Webhook-Zustellungen sie verwenden, zum Aufbau von Integrationen (zum Beispiel Zapier
Beispieldaten). Jedes Ereignis liefert dasselbe Kommentarobjekt, daher muss `event` nur gültig sein.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| event | string | query | Nein |  |
| limit | number | query | Nein |  |

## Antwort

Gibt zurück: `GetWebhookSamplePayloadsResponse`

## Beispiel

[inline-code-attrs-start title = 'getWebhookSamplePayloads Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO API-Schlüssel-Autorisierung konfigurieren: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// unten einkommentieren, um ein Präfix (z.B. Bearer) für den API-Schlüssel einzurichten, falls benötigt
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