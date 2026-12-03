將投票附加到評論，或設定其已有投票的完整狀態。

選項依 id 進行比對：帶有現有選項 id 的選項會保留其票數（並採用新的標籤與位置），未帶 id 的選項會被新增，而未出現在清單中的現有選項則會連同其票數一併移除。

若在已有票數的投票上不保留任何現有選項 id，將刪除所有票數，因此需要 replaceVotes=true。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | path | 是 |  |
| replaceVotes | boolean | query | 否 |  |

## 回應

回傳：[`SavePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/SavePollResponse.php)

## 範例

[inline-code-attrs-start title = 'putPoll 範例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$comment_poll_put_input = new \FastComments\Client\Model\CommentPollPutInput(); // \FastComments\Client\Model\CommentPollPutInput
$replace_votes = True; // bool


try {
    $result = $apiInstance->putPoll($tenant_id, $comment_id, $comment_poll_put_input, $replace_votes);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->putPoll: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]