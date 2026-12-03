Bir anketin toplamlarının ardındaki bireysel oylar, eskiden yeniye doğru.

Bir anket bir yoruma aittir, bu nedenle oylar her zaman tek seferde bir anket olacak şekilde okunur - commentId zorunludur. Bu, koleksiyonun zaten sahip olduğu indeksler üzerindeki her sorguyu korur.

Anketin gizliliğine uyar: anonim bir anketin oyları okunamaz (poll-anonymous), ne burada ne de id ile.

## Parametreler

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | query | Yes |  |
| voterId | string | query | No |  |
| optionId | string | query | No |  |
| skip | integer | query | No |  |

## Yanıt

Döndürür: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVotesResponse.php)

## Örnek

[inline-code-attrs-start title = 'getPollVotes Örneği'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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