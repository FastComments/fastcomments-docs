## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| urlId | string | query | Da |  |
| sso | string | query | Ne |  |
| includeUserInfo | string | query | Ne | Če je nastavljeno, vrne uporabnike za vsak react id (avatarje in uporabniška imena). Sprejema samo "public", ki izpusti zasebne profile. |

## Odgovor

Vrne: `GetV2PageReacts`

## Primer

[inline-code-attrs-start title = 'Primer getV2PageReacts'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Če je nastavljeno, vrne uporabnike za vsak react id (avatarje in uporabniška imena). Sprejema samo \"public\", ki izpusti zasebne profile.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]