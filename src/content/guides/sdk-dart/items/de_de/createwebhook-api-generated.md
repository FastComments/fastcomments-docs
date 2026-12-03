Abonniert eine URL für ein Kommentarereignis (REST-Hook-Abonnement). Wird dieselbe URL erneut für dasselbe
Ereignis und dieselbe Domain abonniert, wird das bestehende Abonnement zurückgegeben. Zustellungen sind mit HMAC signiert, siehe
Webhooks-Anleitung; der Legacy-`token`-Header wird niemals an API-Abonnements gesendet.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Antwort

Gibt zurück: `CreateWebhookResponse`

## Beispiel

[inline-code-attrs-start title = 'createWebhook Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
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