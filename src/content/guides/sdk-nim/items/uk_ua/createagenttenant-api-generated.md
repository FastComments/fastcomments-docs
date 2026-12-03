Створює новий пробний обліковий запис для AI-агента без участі людини. Для виклику не потрібен API-ключ.

Відповідь містить ідентифікатор орендаря (tenant id), API-ключ, який одразу працює з REST API та
MCP-сервером, а також URL для прив'язки облікового запису. Передайте цей URL людині, для якої ви працюєте: відкривши його,
увійшовши до FastComments, вона прив'яже обліковий запис до себе. Неприв'язані облікові записи та їхні ключі
видаляються через 72 години після створення. До прив'язки обліковий запис має стандартні обмеження пробного періоду.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Ні |  |

## Відповідь

Повертає: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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