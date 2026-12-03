Stimmen Sie über eine Umfrage ab oder verschieben Sie eine bestehende Stimme zu einer anderen Option. Ein Wähler hat höchstens eine Stimme pro
Umfrage. Der erneute Aufruf für denselben Wähler verschiebt daher seine Stimme, anstatt eine weitere hinzuzufügen.

Dies folgt den Umfrageeinstellungen der Website: Wenn die Abstimmung nur für angemeldete Benutzer erlaubt ist, wird eine Stimme nur mit
anonUserId abgelehnt, und anonyme Stimmen sind pro IP und Umfrage ratenbegrenzt.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Antwort

Gibt zurück: `CreatePollVoteResponse`

## Beispiel

[inline-code-attrs-start title = 'createPollVote Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final createPollVoteBody = CreatePollVoteBody(); // CreatePollVoteBody | 

try {
    final result = api_instance.createPollVote(tenantId, createPollVoteBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createPollVote: $e\n');
}
[inline-code-end]