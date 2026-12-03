為 AI 代理建立新的試用帳戶，無需人工註冊。呼叫此 API 不需要 API 金鑰。

回應包含租戶 ID、一個可立即用於 REST API 與 MCP 伺服器的 API 金鑰，以及一個認領 URL。請將該認領 URL 提供給您所服務的人員：在登入 FastComments 的狀態下開啟該連結，即可將帳戶綁定至該使用者。未認領的帳戶及其金鑰會在建立後 72 小時刪除。在認領之前，該帳戶受標準試用限制約束。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | 是 |  |

## 回應

回傳：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## 範例

[inline-code-attrs-start title = 'createAgentTenant 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **注意：** 上述回應的 mutator/accessor 名稱（例如 `getTenantId`）可能會因您產生的 SDK 而異 — 請對照您本地的 `CreateAgentTenantResponse` 類別定義進行確認。
[inline-code-end]