Stem op een poll, of verplaats een bestaande stem naar een andere optie. Een stemmer heeft maximaal één stem per
poll, dus het opnieuw aanroepen voor dezelfde stemmer verplaatst hun stem in plaats van er een toe te voegen.

Dit volgt de poll-instellingen van de site: als stemmen alleen is ingesteld voor ingelogde gebruikers, wordt een stem met alleen een
anonUserId geweigerd, en anonieme stemmen worden per IP per poll beperkt in snelheid.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Response

Retourneert: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreatePollVoteResponse.php)

## Voorbeeld

[inline-code-attrs-start title = 'createPollVote Voorbeeld'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$create_poll_vote_body = new \FastComments\Client\Model\CreatePollVoteBody(); // \FastComments\Client\Model\CreatePollVoteBody


try {
    $result = $apiInstance->createPollVote($tenant_id, $create_poll_vote_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createPollVote: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]