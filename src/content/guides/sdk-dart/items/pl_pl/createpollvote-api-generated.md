Zapisz głos w ankiecie lub przenieś istniejący głos na inną opcję. Głosujący ma maksymalnie jeden głos na ankietę, więc ponowne wywołanie dla tego samego głosującego przenosi jego głos, a nie dodaje nowego.

Operacja respektuje ustawienia ankiet witryny: jeśli głosowanie jest ograniczone do zalogowanych użytkowników, głos zawierający tylko anonUserId zostanie odrzucony, a anonimowe głosy są ograniczone limitem na IP na ankietę.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |

## Odpowiedź

Zwraca: `CreatePollVoteResponse`

## Przykład

[inline-code-attrs-start title = 'Przykład createPollVote'; type = ''; isFunctional = false; inline-code-attrs-end]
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