Креира нови пробни налог за AI агента без људске регистрације. Није потребан API кључ за позив овога.

Одговор садржи ID станара (tenant id), API кључ који одмах ради са REST API-јем и MCP сервером, и URL за преузимање налога (claim URL). Дајте claim URL особи за којом радите: отварање тог URL-а док је пријављен на FastComments везује налог за њу. Непреузети налоги, као и њихови кључеви, бришу се 72 сата након креирања. Док налог није преузет, он има стандардна пробна ограничења.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Не |  |

## Одговор

Враћа: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Пример

[inline-code-attrs-start title = 'createAgentTenant пример'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createAgentTenant(
  createAgentTenantBody = CreateAgentTenantBody(
    tenantName = "acme-corp",
    adminEmail = "admin@acmecorp.com"
  )
)

if response.isSome:
  let tenant = response.get()
  echo "Tenant created: ", tenant.repr
else:
  echo "Failed to create tenant: ", httpResponse.status
[inline-code-end]