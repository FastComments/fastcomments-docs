Oversætter de givne kommentarer til widgettens locale. Kun tilgængelig når den matchende widget-tilpasningsregel har Comment Translation sat til Automatic eller Manual.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| sso | string | query | Nej |  |
| locale | string | query | Nej |  |

## Svar

Returnerer: `CommentTranslationsResponse`

## Eksempel

[inline-code-attrs-start title = 'translateComments Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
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