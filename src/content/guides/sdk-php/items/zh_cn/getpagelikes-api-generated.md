页面的点赞数，可选包含点赞的用户。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| urlId | string | query | 是 |  |
| includeUserInfo | string | query | 否 | "public" 省略具有私密资料的用户，"include-private" 则包含他们。 |

## 响应

返回：[`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPageLikesAPIResponse.php)

## 示例

[inline-code-attrs-start title = 'getPageLikes 示例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// 配置 API 密钥授权：api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// 如有需要，取消下方注释以设置 API 密钥的前缀（例如 Bearer）
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // 如果你想使用自定义 http 客户端，请传入实现了 `GuzzleHttp\ClientInterface` 的客户端。
    // 这是可选的，默认将使用 `GuzzleHttp\Client`。
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$include_user_info = new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(); // \FastComments\Client\Model\PageReactIncludeUserInfo | \"public\" 省略具有私密资料的用户，\"include-private\" 则包含他们。


try {
    $result = $apiInstance->getPageLikes($tenant_id, $url_id, $include_user_info);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getPageLikes: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]