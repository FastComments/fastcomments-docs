De individuele stemmen achter de totalen van één poll, van oud naar nieuw.

Een poll hoort bij een comment, dus stemmen worden altijd per poll opgevraagd - commentId is verplicht. Zo blijft
elke query binnen de indexen die de collectie al heeft.

Volgt de privacy-instelling van de poll: de stemmen van een anonieme poll kunnen niet worden gelezen (poll-anonymous), hier noch via id.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | query | Ja |  |
| voterId | string | query | Nee |  |
| optionId | string | query | Nee |  |
| skip | integer | query | Nee |  |

## Response

Retourneert: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVotesResponse.php)

## Voorbeeld

[inline-code-attrs-start title = 'getPollVotes Voorbeeld'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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