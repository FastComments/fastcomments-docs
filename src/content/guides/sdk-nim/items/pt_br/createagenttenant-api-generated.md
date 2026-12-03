Cria uma nova conta de teste para um agente de IA sem cadastro humano. Não é necessária uma chave de API para chamar este endpoint.

A resposta contém o id do tenant, uma chave de API que funciona imediatamente contra a API REST e o servidor MCP, e uma URL de reivindicação. Forneça a URL de reivindicação ao humano para quem você está trabalhando: ao abri-la enquanto estiver logado no FastComments, a conta é vinculada a ele. Contas não reivindicadas, e suas chaves, são excluídas 72 horas após a criação. Até ser reivindicada, a conta possui os limites padrão de teste.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Não |  |

## Resposta

Retorna: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createAgentTenant(
  createAgentTenantBody = CreateAgentTenantBody(
    tenantName = "acme-corp",
    adminEmail = "admin@acmecorp.com"
  )
)

if response.isSome:
  let tenant = response.get()
  echo "Tenant criado: ", tenant.repr
else:
  echo "Falha ao criar o tenant: ", httpResponse.status
[inline-code-end]