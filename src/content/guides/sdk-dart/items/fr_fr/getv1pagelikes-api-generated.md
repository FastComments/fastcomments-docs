## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | path | Oui |  |
| urlId | string | query | Oui |  |
| sso | string | query | Non |  |
| includeUserInfo | string | query | Non | Lorsqu'il est défini, renvoie les utilisateurs qui ont aimé la page (avatars et noms d'utilisateur). Seule la valeur « public » est acceptée, ce qui omet les profils privés. |

## Réponse

Renvoie : `GetV1PageLikes`

## Exemple

[inline-code-attrs-start title = 'Exemple getV1PageLikes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Lorsqu'il est défini, renvoie les utilisateurs qui ont aimé la page (avatars et noms d'utilisateur). Seule la valeur \"public\" est acceptée, ce qui omet les profils privés.

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]