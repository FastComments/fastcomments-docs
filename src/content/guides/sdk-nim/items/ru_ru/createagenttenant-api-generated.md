Создает новую пробную учетную запись для ИИ-агента без участия человека. Для вызова не требуется API-ключ.

Ответ содержит идентификатор tenant, API-ключ, который сразу работает с REST API и MCP-сервером, а также URL для подтверждения (claim URL). Передайте claim URL человеку, на которого вы работаете: открыв его, войдя в FastComments, он привяжет учетную запись к себе. Неподтвержденные учетные записи и их ключи удаляются через 72 часа после создания. До подтверждения на учетную запись действуют стандартные ограничения пробного периода.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Нет |  |

## Ответ

Возвращает: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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