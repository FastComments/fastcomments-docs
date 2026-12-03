Liczba polubień strony, opcjonalnie z użytkownikami, którzy ją polubili.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| urlId | string | query | Tak |  |
| includeUserInfo | string | query | Nie | "public" pomija użytkowników z prywatnymi profilami, "include-private" ich uwzględnia. |

## Odpowiedź

Zwraca: `GetPageLikesAPIResponse`

## Przykład

[inline-code-attrs-start title = 'Przykład getPageLikes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Skonfiguruj autoryzację klucza API: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// odkomentuj poniżej, aby ustawić prefiks (np. Bearer) dla klucza API, jeśli to potrzebne
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\" pomija użytkowników z prywatnymi profilami, \"include-private\" ich uwzględnia.

try {
    final result = api_instance.getPageLikes(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageLikes: $e\n');
}
[inline-code-end]