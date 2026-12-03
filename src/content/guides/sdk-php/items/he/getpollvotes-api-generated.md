הקולות הבודדים מאחורי ספירות הסקר, מהישן לחדש.

סקר שייך לתגובה, ולכן קולות נקראים תמיד סקר אחד בכל פעם - commentId נדרש. זה
מבטיח שכל שאילתה תשתמש באינדקסים שכבר קיימים באוסף.

מכבד את פרטיות הסקר: את קולותיו של סקר אנונימי לא ניתן לקרוא (poll-anonymous), כאן או לפי מזהה.

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | query | Yes |  |
| voterId | string | query | No |  |
| optionId | string | query | No |  |
| skip | integer | query | No |  |

## תשובה

מחזיר: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVotesResponse.php)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getPollVotes'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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