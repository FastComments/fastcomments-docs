## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| sso | string | query | Nej |  |
| includeUserInfo | string | query | Nej | Når det er sat, returneres brugerne for hver react-id (avatars og brugernavne). Kun "public" accepteres, hvilket udelader private profiler. |

## Svar

Returnerer: `GetV2PageReacts`

## Eksempel

[inline-code-attrs-start title = 'getV2PageReacts Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Når det er sat, returneres brugerne for hver react-id (avatars og brugernavne). Kun \"public\" accepteres, hvilket udelader private profiler.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]