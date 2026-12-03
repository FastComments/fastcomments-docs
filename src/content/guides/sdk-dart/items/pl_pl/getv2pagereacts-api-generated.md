## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Tak |  |
| urlId | string | query | Tak |  |
| sso | string | query | Nie |  |
| includeUserInfo | string | query | Nie | Po ustawieniu zwraca użytkowników dla każdego identyfikatora reakcji (awatary i nazwy użytkowników). Akceptowana jest tylko wartość "public", która pomija profile prywatne. |

## Odpowiedź

Zwraca: `GetV2PageReacts`

## Przykład

[inline-code-attrs-start title = 'Przykład getV2PageReacts'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Po ustawieniu zwraca użytkowników dla każdego identyfikatora reakcji (awatary i nazwy użytkowników). Akceptowana jest tylko wartość \"public\", która pomija profile prywatne.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]