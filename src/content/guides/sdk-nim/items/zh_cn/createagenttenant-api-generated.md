为 AI 代理创建一个新的试用账户，无需人工注册。调用此接口不需要 API 密钥。

响应中包含租户 ID、一个可立即用于 REST API 和 MCP 服务器的 API 密钥，以及一个认领 URL。请将认领 URL 提供给您所服务的人类用户：在登录 FastComments 的状态下打开该链接，即可将账户绑定到该用户。未认领的账户及其密钥将在创建 72 小时后被删除。在认领之前，账户受标准试用限制。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | 否 |  |

## 响应

返回：[`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## 示例

[inline-code-attrs-start title = 'createAgentTenant 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createAgentTenant(
  createAgentTenantBody = CreateAgentTenantBody(
    tenantName = "acme-corp",
    adminEmail = "admin@acmecorp.com"
  )
)

if response.isSome:
  let tenant = response.get()
  echo "租户已创建: ", tenant.repr
else:
  echo "创建租户失败: ", httpResponse.status
[inline-code-end]