Създава нов пробен акаунт за AI агент без човешка регистрация. Не е необходим API ключ за извикване на това.

Отговорът съдържа tenant id, API ключ, който работи веднага срещу REST API и
MCP сървъра, и claim URL. Дайте claim URL на човека, за когото работите: отварянето му докато
сте влезли във FastComments прикачва акаунта към него. Непотърсени акаунти, заедно с техните ключове,
се изтриват 72 часа след създаването. До потвърждаване (claim), акаунтът има стандартните пробни ограничения.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Не |  |

## Отговор

Връща: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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