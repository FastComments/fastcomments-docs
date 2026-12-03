## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 是 |  |
| commentId | string | path | 是 |  |
| urlId | string | query | 否 |  |
| broadcastId | string | query | 否 |  |
| sso | string | query | 否 |  |

## 响应

返回：[`VotePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/VotePollResponse.php)

## 示例

[inline-code-attrs-start title = 'votePoll 示例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // 如果你想使用自定义的 http 客户端，请传入实现了 `GuzzleHttp\ClientInterface` 的客户端。
    // 这是可选的，默认将使用 `GuzzleHttp\Client`。
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$comment_id = 'comment_id_example'; // string
$vote_poll_body = new \FastComments\Client\Model\VotePollBody(); // \FastComments\Client\Model\VotePollBody
$options = [
    'url_id' => 'url_id_example', // string
    'broadcast_id' => 'broadcast_id_example', // string
    'sso' => 'sso_example', // string
];


try {
    $result = $apiInstance->votePoll($tenant_id, $comment_id, $vote_poll_body, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->votePoll: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]