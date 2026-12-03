투표의 집계를 유지한 채로 투표를 그 자리에서 수정합니다: 질문을 변경하거나, 옵션의 라벨을 다시 지정하거나, 투표를 닫거나 다시 열거나, 투표자를 볼 수 있는 대상을 변경할 수 있습니다. 옵션은 id로 지정됩니다 - 옵션을 추가, 제거 또는 재정렬하려면 전체 목록을 PUT하세요.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| commentId | string | path | 예 |  |

## 응답

반환값: [`SavePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/SavePollResponse.php)

## 예제

[inline-code-attrs-start title = 'patchPoll 예제'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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