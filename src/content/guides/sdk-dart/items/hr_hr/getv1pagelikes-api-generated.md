## Parametri

| Naziv | Vrsta | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| urlId | string | query | Da |  |
| sso | string | query | Ne |  |
| includeUserInfo | string | query | Ne | Kada je postavljeno, vraća korisnike koji su lajkali stranicu (avatari i korisnička imena). Prihvaća se samo "public", koji izostavlja privatne profile. |

## Odgovor

Vraća: `GetV1PageLikes`

## Primjer

[inline-code-attrs-start title = 'Primjer za getV1PageLikes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Kada je postavljeno, vraća korisnike koji su lajkali stranicu (avatari i korisnička imena). Prihvaća se samo \"public\", koji izostavlja privatne profile.

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]