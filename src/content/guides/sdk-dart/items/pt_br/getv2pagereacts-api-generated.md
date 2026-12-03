## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sim |  |
| urlId | string | query | Sim |  |
| sso | string | query | Não |  |
| includeUserInfo | string | query | Não | Quando definido, retorna os usuários para cada id de reação (avatars e nomes de usuário). Apenas "public" é aceito, o que omite perfis privados. |

## Resposta

Retorna: `GetV2PageReacts`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getV2PageReacts'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Quando definido, retorna os usuários para cada id de reação (avatars e nomes de usuário). Apenas \"public\" é aceito, o que omite perfis privados.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]