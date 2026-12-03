為 AI 代理建立新的試用帳戶，無需人工註冊。呼叫此 API 不需要 API 金鑰。

回應包含租戶 ID、一個可立即用於 REST API 與 MCP 伺服器的 API 金鑰，以及一個認領 URL。請將該認領 URL 提供給您所服務的人員：在登入 FastComments 的狀態下開啟該連結，即可將帳戶綁定至該使用者。未認領的帳戶及其金鑰將在建立後 72 小時被刪除。在認領之前，該帳戶受標準試用限制約束。

## 回應

回傳：`CreateAgentTenantResponse`

## 範例

[inline-code-attrs-start title = 'createAgentTenant 範例'; type = ''; isFunctional = false; inline-code-attrs-end]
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