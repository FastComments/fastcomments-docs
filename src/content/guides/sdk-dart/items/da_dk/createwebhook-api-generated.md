Tilmelder en URL til en kommentarbegivenhed (REST hook-tilmelding). Tilmelding af samme URL til samme begivenhed og domæne igen returnerer den eksisterende tilmelding. Leveringer er HMAC-signerede, se webhooks-guiden; den forældede `token`-header sendes aldrig til API-tilmeldinger.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Svar

Returnerer: `CreateWebhookResponse`

## Eksempel

[inline-code-attrs-start title = 'createWebhook Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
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