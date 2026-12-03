Registra um voto em uma enquete ou move um voto existente para uma opção diferente. Um eleitor tem no máximo um voto por enquete, então chamar isso novamente para o mesmo eleitor move o voto dele em vez de adicionar outro.

Isso obedece às configurações de enquete do site: se a votação estiver definida apenas para usuários logados, um voto com apenas um anonUserId é rejeitado, e votos anônimos têm limite de taxa por IP por enquete.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |

## Resposta

Retorna: `CreatePollVoteResponse`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de createPollVote'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final createPollVoteBody = CreatePollVoteBody(); // CreatePollVoteBody | 

try {
    final result = api_instance.createPollVote(tenantId, createPollVoteBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createPollVote: $e\n');
}
[inline-code-end]