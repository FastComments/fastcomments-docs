單一投票背後的個別票數，由舊到新排列。

投票屬於某則留言，因此票數一次只能讀取一個投票 - commentId 為必填。這樣可確保每個查詢都使用集合已有的索引。

遵循投票的隱私設定：匿名投票的票數無法被讀取（poll-anonymous），無論是透過此端點或依 id 讀取。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|------|------|------|
| tenantId | string | query | 是 |  |
| commentId | string | query | 是 |  |
| voterId | string | query | 否 |  |
| optionId | string | query | 否 |  |
| skip | integer | query | 否 |  |

## 回應

回傳：[`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVotesResponse.php)

## 範例

[inline-code-attrs-start title = 'getPollVotes 範例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$options = [
    'voter_id' => 'voter_id_example', // string
    'option_id' => 'option_id_example', // string
    'skip' => 56, // int
];


try {
    $result = $apiInstance->getPollVotes($tenant_id, $comment_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getPollVotes: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]