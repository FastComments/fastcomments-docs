Traduce i commenti forniti nella locale del widget. Disponibile solo quando la regola di personalizzazione del widget corrispondente ha Comment Translation impostato su Automatic o Manual.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sì |  |
| urlId | string | query | Sì |  |
| sso | string | query | No |  |
| locale | string | query | No |  |

## Risposta

Restituisce: `CommentTranslationsResponse`

## Esempio

[inline-code-attrs-start title = 'Esempio di translateComments'; type = ''; isFunctional = false; inline-code-attrs-end]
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