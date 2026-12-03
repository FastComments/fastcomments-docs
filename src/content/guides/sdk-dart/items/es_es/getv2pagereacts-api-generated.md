## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sí |  |
| urlId | string | query | Sí |  |
| sso | string | query | No |  |
| includeUserInfo | string | query | No | Cuando se establece, devuelve los usuarios para cada id de reacción (avatares y nombres de usuario). Solo se acepta "public", que omite los perfiles privados. |

## Respuesta

Devuelve: `GetV2PageReacts`

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getV2PageReacts'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Cuando se establece, devuelve los usuarios para cada id de reacción (avatares y nombres de usuario). Solo se acepta \"public\", que omite los perfiles privados.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]