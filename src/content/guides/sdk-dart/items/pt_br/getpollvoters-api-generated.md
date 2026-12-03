Quem votou em qual opção. Enquetes anônimas nunca respondem, enquetes somente para administradores respondem apenas para um administrador ou moderador.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sim |  |
| commentId | string | path | Sim |  |
| urlId | string | query | Não |  |
| page | integer | query | Não |  |
| search | string | query | Não |  |
| sso | string | query | Não |  |

## Resposta

Retorna: `GetPollVoterNamesSuccessResponse`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPollVoters'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final urlId = urlId_example; // String | 
final page = 56; // int | 
final search = search_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.getPollVoters(tenantId, commentId, GetPollVotersOptions(urlId: urlId, page: page, search: search, sso: sso));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getPollVoters: $e\n');
}
[inline-code-end]