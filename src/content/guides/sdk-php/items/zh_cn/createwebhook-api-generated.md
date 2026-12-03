将 URL 订阅到评论事件（REST hook 订阅）。将同一 URL 再次订阅到相同的事件和域名时，会返回现有的订阅。交付内容使用 HMAC 签名，请参阅 webhooks 指南；旧版 `token` 请求头永远不会发送到 API 订阅。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |

## 响应

返回：[`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateWebhookResponse.php)

## 示例

[inline-code-attrs-start title = 'createWebhook 示例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// 配置 API 密钥授权：api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// 如有需要，取消下方注释以设置 API 密钥前缀（例如 Bearer）
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // 如果你想使用自定义 http 客户端，请传入实现了 `GuzzleHttp\ClientInterface` 的客户端。
    // 这是可选的，默认将使用 `GuzzleHttp\Client`。
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$create_webhook_params = new \FastComments\Client\Model\CreateWebhookParams(); // \FastComments\Client\Model\CreateWebhookParams


try {
    $result = $apiInstance->createWebhook($tenant_id, $create_webhook_params);
    print_r($result);
} catch (Exception $e) {
    echo '调用 DefaultApi->createWebhook 时出现异常: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]