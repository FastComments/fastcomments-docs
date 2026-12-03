De enkelte stemmer bag én afstemnings totaler, ældste først.

En afstemning hører til en kommentar, så stemmer læses altid én afstemning ad gangen - commentId er påkrævet. Det
holder enhver forespørgsel på de indeks, som samlingen allerede har.

Følger afstemningens privatliv: stemmerne i en anonym afstemning kan ikke læses (poll-anonymous), hverken her eller via id.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | query | Ja |  |
| voterId | string | query | Nej |  |
| optionId | string | query | Nej |  |
| skip | integer | query | Nej |  |

## Svar

Returnerer: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVotesResponse.php)

## Eksempel

[inline-code-attrs-start title = 'getPollVotes Eksempel'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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