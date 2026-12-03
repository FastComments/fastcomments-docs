Contagem de curtidas de uma página, opcionalmente com os usuários que curtiram.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| urlId | string | query | Sim |  |
| includeUserInfo | string | query | Não | "public" omite usuários com perfis privados, "include-private" os inclui. |

## Resposta

Retorna: `GetPageLikesAPIResponse`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPageLikes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\" omite usuários com perfis privados, \"include-private\" os inclui.

try {
    final result = api_instance.getPageLikes(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageLikes: $e\n');
}
[inline-code-end]