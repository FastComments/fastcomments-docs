## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sí |  |
| urlId | string | query | Sí |  |
| sso | string | query | No |  |
| includeUserInfo | string | query | No | Cuando se establece, devuelve los usuarios que dieron "me gusta" a la página (avatares y nombres de usuario). Solo se acepta "public", que omite los perfiles privados. |

## Respuesta

Devuelve: `GetV1PageLikes`

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getV1PageLikes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Cuando se establece, devuelve los usuarios que dieron \"me gusta\" a la página (avatares y nombres de usuario). Solo se acepta \"public\", que omite los perfiles privados.

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]