## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | path | Evet |  |
| commentId | string | path | Evet |  |
| urlId | string | query | Hayır |  |
| broadcastId | string | query | Hayır |  |
| sso | string | query | Hayır |  |

## Yanıt

Döndürür: [`VotePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/VotePollResponse.php)

## Örnek

[inline-code-attrs-start title = 'votePoll Örneği'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Özel bir http istemcisi kullanmak istiyorsanız, `GuzzleHttp\ClientInterface` uygulayan istemcinizi iletin.
    // Bu isteğe bağlıdır, varsayılan olarak `GuzzleHttp\Client` kullanılacaktır.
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