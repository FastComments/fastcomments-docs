## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| sso | string | query | Nein |  |
| includeUserInfo | string | query | Nein | Wenn gesetzt, werden die Benutzer für jede React-ID zurückgegeben (Avatare und Benutzernamen). Nur „public" wird akzeptiert, wodurch private Profile weggelassen werden. |

## Antwort

Gibt zurück: `GetV2PageReacts`

## Beispiel

[inline-code-attrs-start title = 'getV2PageReacts Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Wenn gesetzt, werden die Benutzer für jede React-ID zurückgegeben (Avatare und Benutzernamen). Nur \"public\" wird akzeptiert, wodurch private Profile weggelassen werden.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]