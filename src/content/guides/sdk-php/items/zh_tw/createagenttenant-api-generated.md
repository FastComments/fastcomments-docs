為 AI 代理建立新的試用帳戶，無需人工註冊。呼叫此 API 不需要 API 金鑰。

回應包含租戶 ID、一個可立即用於 REST API 與 MCP 伺服器的 API 金鑰，以及一個認領 URL。請將認領 URL 提供給您所服務的人員：在登入 FastComments 的狀態下開啟該 URL，即可將此帳戶綁定至該使用者。未認領的帳戶及其金鑰將在建立 72 小時後刪除。在認領之前，該帳戶受標準試用限制約束。

## 回應

回傳：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## 範例

[inline-code-attrs-start title = 'createAgentTenant 範例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // 如果您想使用自訂的 http client，請傳入您實作了 `GuzzleHttp\ClientInterface` 的 client。
    // 這是選填的，預設會使用 `GuzzleHttp\Client`。
    new GuzzleHttp\Client()
);

$create_agent_tenant_body = new \FastComments\Client\Model\CreateAgentTenantBody(); // \FastComments\Client\Model\CreateAgentTenantBody


try {
    $result = $apiInstance->createAgentTenant($create_agent_tenant_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createAgentTenant: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]