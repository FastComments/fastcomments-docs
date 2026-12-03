Cria uma nova conta de teste para um agente de IA sem cadastro humano. Nenhuma chave de API é necessária para chamar este endpoint.

A resposta contém o id do tenant, uma chave de API que funciona imediatamente contra a API REST e o servidor MCP, e uma URL de reivindicação (claim URL). Entregue a URL de reivindicação à pessoa para quem você está trabalhando: ao abri-la enquanto está logado no FastComments, a conta é vinculada a ela. Contas não reivindicadas, e suas chaves, são excluídas 72 horas após a criação. Até ser reivindicada, a conta possui os limites padrão de teste.

## Resposta

Retorna: `CreateAgentTenantResponse`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de createAgentTenant'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = DefaultApi();
final createAgentTenantBody = CreateAgentTenantBody(); // CreateAgentTenantBody | 

try {
    final result = api_instance.createAgentTenant(createAgentTenantBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createAgentTenant: $e\n');
}
[inline-code-end]