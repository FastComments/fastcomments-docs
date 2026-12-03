为 AI 代理创建一个新的试用账户，无需人工注册。调用此接口无需 API 密钥。

响应包含租户 ID、一个可立即用于 REST API 和 MCP 服务器的 API 密钥，以及一个认领 URL。将认领 URL 提供给您所服务的人员：在登录 FastComments 的状态下打开该链接，即可将账户绑定到他们。未认领的账户及其密钥将在创建 72 小时后被删除。在认领之前，账户受标准试用限制约束。

## 响应

返回：`CreateAgentTenantResponse`

## 示例

[inline-code-attrs-start title = 'createAgentTenant 示例'; type = ''; isFunctional = false; inline-code-attrs-end]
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