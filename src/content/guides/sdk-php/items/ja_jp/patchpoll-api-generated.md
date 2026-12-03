投票をその場で編集し、集計結果を保持します: 質問の変更、選択肢のラベル変更、投票の締め切り・再開、投票者の閲覧権限の変更などが可能です。選択肢は id で指定されます - 追加、削除、並べ替えを行うには、全リストを PUT してください。

## パラメータ

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | path | Yes |  |

## レスポンス

戻り値: [`SavePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/SavePollResponse.php)

## 例

[inline-code-attrs-start title = 'patchPoll の例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$comment_id = 'comment_id_example'; // string
$comment_poll_patch = new \FastComments\Client\Model\CommentPollPatch(); // \FastComments\Client\Model\CommentPollPatch


try {
    $result = $apiInstance->patchPoll($tenant_id, $comment_id, $comment_poll_patch);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->patchPoll: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]