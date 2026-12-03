どの選択肢に誰が投票したかを示します。匿名投票の場合は回答しません。管理者限定の投票の場合は、管理者またはモデレーターのみに回答します。

## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | path | はい |  |
| commentId | string | path | はい |  |
| urlId | string | query | いいえ |  |
| page | integer | query | いいえ |  |
| search | string | query | いいえ |  |
| sso | string | query | いいえ |  |

## レスポンス

戻り値: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVoterNamesSuccessResponse.php)

## 例

[inline-code-attrs-start title = 'getPollVoters の例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // カスタム HTTP クライアントを使用したい場合は、`GuzzleHttp\ClientInterface` を実装したクライアントを渡してください。
    // これは省略可能で、デフォルトでは `GuzzleHttp\Client` が使用されます。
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