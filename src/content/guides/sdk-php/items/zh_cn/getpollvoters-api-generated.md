谁投票给了哪个选项。匿名投票从不返回答案，仅限管理员的投票只对管理员或版主返回答案。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 是 |  |
| commentId | string | path | 是 |  |
| urlId | string | query | 否 |  |
| page | integer | query | 否 |  |
| search | string | query | 否 |  |
| sso | string | query | 否 |  |

## 响应

返回：[`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVoterNamesSuccessResponse.php)

## 示例

[inline-code-attrs-start title = 'getPollVoters 示例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$options = [
    'url_id' => 'url_id_example', // string
    'page' => 56, // int
    'search' => 'search_example', // string
    'sso' => 'sso_example', // string
];


try {
    $result = $apiInstance->getPollVoters($tenant_id, $comment_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->getPollVoters: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]