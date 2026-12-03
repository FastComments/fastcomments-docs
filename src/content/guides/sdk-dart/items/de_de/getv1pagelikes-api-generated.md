## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| sso | string | query | Nein |  |
| includeUserInfo | string | query | Nein | Wenn gesetzt, werden die Benutzer zurückgegeben, denen die Seite gefallen hat (Avatare und Benutzernamen). Nur „public" wird akzeptiert, wodurch private Profile ausgelassen werden. |

## Antwort

Gibt zurück: `GetV1PageLikes`

## Beispiel

[inline-code-attrs-start title = 'getV1PageLikes Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Wenn gesetzt, werden die Benutzer zurückgegeben, denen die Seite gefallen hat (Avatare und Benutzernamen). Nur \"public\" wird akzeptiert, wodurch private Profile ausgelassen werden.

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]