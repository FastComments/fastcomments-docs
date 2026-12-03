Ostatnie komentarze w dokładnie takiej postaci, jakiej używają dostarczenia webhooków, przydatne do budowania integracji (na przykład przykładowe dane dla Zapier). Każde zdarzenie dostarcza ten sam obiekt komentarza, więc `event` musi być jedynie prawidłowy.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| event | string | query | Nie |  |
| limit | number | query | Nie |  |

## Odpowiedź

Zwraca: `GetWebhookSamplePayloadsResponse`

## Przykład

[inline-code-attrs-start title = 'Przykład getWebhookSamplePayloads'; type = ''; isFunctional = false; inline-code-attrs-end]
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