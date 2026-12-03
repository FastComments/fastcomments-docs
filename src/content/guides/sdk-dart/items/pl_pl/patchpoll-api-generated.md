Edytuj ankietę w miejscu, zachowując jej wyniki: zmień pytanie, zmień etykietę opcji, zamknij lub otwórz ponownie ankietę
albo zmień, kto może widzieć głosujących. Opcje są adresowane przez id - aby je dodać, usunąć lub zmienić ich kolejność, wyślij PUT z pełną listą.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| commentId | string | path | Tak |  |

## Odpowiedź

Zwraca: `SavePollResponse`

## Przykład

[inline-code-attrs-start title = 'Przykład patchPoll'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Skonfiguruj autoryzację klucza API: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// odkomentuj poniżej, aby ustawić prefiks (np. Bearer) dla klucza API, jeśli to konieczne
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPatch = CommentPollPatch(); // CommentPollPatch | 

try {
    final result = api_instance.patchPoll(tenantId, commentId, commentPollPatch);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->patchPoll: $e\n');
}
[inline-code-end]