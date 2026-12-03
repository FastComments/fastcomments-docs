Tłumaczy podane komentarze na język widgetu. Dostępne tylko wtedy, gdy odpowiadająca reguła dostosowania widgetu ma ustawione Comment Translation na Automatic lub Manual.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Tak |  |
| urlId | string | query | Tak |  |
| sso | string | query | Nie |  |
| locale | string | query | Nie |  |

## Odpowiedź

Zwraca: `CommentTranslationsResponse`

## Przykład

[inline-code-attrs-start title = 'Przykład translateComments'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final commentTranslationsRequest = CommentTranslationsRequest(); // CommentTranslationsRequest | 
final sso = sso_example; // String | 
final locale = locale_example; // String | 

try {
    final result = api_instance.translateComments(tenantId, urlId, commentTranslationsRequest, TranslateCommentsOptions(sso: sso, locale: locale));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->translateComments: $e\n');
}
[inline-code-end]