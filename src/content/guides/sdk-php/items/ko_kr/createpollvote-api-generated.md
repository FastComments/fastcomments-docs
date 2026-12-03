투표(poll)에 새 투표를 기록하거나, 기존 투표를 다른 선택지로 이동합니다. 투표자는 투표당 최대 하나의 표만 가질 수 있으므로, 동일한 투표자에 대해 이 API를 다시 호출하면 표가 추가되는 것이 아니라 기존 표가 이동됩니다.

이 API는 사이트의 투표 설정을 따릅니다. 투표가 로그인 사용자로 제한된 경우 anonUserId만 포함된 투표는 거부되며, 익명 투표는 IP별 투표별로 속도 제한이 적용됩니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |

## 응답

반환값: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreatePollVoteResponse.php)

## 예제

[inline-code-attrs-start title = 'createPollVote 예제'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// API 키 인증 구성: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// 필요한 경우 아래 주석을 해제하여 API 키에 접두사(예: Bearer)를 설정하세요
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // 사용자 지정 http 클라이언트를 사용하려면 `GuzzleHttp\ClientInterface`를 구현하는 클라이언트를 전달하세요.
    // 선택 사항이며, 기본값으로 `GuzzleHttp\Client`가 사용됩니다.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$create_poll_vote_body = new \FastComments\Client\Model\CreatePollVoteBody(); // \FastComments\Client\Model\CreatePollVoteBody


try {
    $result = $apiInstance->createPollVote($tenant_id, $create_poll_vote_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createPollVote: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]