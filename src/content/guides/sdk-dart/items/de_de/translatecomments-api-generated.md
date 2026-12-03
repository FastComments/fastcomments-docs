Übersetzt die angegebenen Kommentare in die Widget-Sprache. Nur verfügbar, wenn die entsprechende Widget-Anpassungsregel für Comment Translation auf Automatic oder Manual eingestellt ist.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| sso | string | query | Nein |  |
| locale | string | query | Nein |  |

## Antwort

Gibt zurück: `CommentTranslationsResponse`

## Beispiel

[inline-code-attrs-start title = 'translateComments Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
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