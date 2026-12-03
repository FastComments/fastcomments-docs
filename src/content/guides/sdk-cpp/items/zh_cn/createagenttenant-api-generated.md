为 AI 代理创建一个新的试用账户，无需人工注册。调用此接口不需要 API 密钥。

响应中包含租户 ID、一个可立即用于 REST API 和 MCP 服务器的 API 密钥，以及一个认领 URL。请将认领 URL 提供给您所服务的人类用户：在登录 FastComments 的状态下打开该链接，即可将账户绑定到该用户。未认领的账户及其密钥将在创建 72 小时后被删除。在认领之前，该账户受标准试用限制约束。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | 是 |  |

## 响应

返回：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## 示例

[inline-code-attrs-start title = 'createAgentTenant 示例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
auto body = std::make_shared<CreateAgentTenantBody>();
body->setName(u"Acme Support Team");
body->setDomain(u"support.acme.com");
body->setEmail(u"agent@acme.com");

api->createAgentTenant(body).then([](std::shared_ptr<CreateAgentTenantResponse> result) {
    if (result->getTenantId()) {
        std::wcout << u"Tenant created: " << result->getTenantId().get() << std::endl;
    }
}).wait();
```

> **注意：** 上述响应的修改器/访问器名称（例如 `getTenantId`）可能因您生成的 SDK 而异——请对照您本地的 `CreateAgentTenantResponse` 类定义进行确认。
[inline-code-end]