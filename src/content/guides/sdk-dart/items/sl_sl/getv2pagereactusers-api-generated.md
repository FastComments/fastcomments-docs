## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| urlId | string | query | Da |  |
| id | string | query | Da |  |
| sso | string | query | Ne |  |

## Odgovor

Vrne: `GetV2PageReactUsersResponse`

## Primer

[inline-code-attrs-start title = 'Primer getV2PageReactUsers'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final id = id_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.getV2PageReactUsers(tenantId, urlId, id, sso);
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReactUsers: $e\n');
}
[inline-code-end]