Oddajte glas na anketi ali premaknite obstoječi glas na drugo možnost. Glasovalec ima na anketo največ en glas, zato ponovni klic za istega glasovalca premakne njegov glas, namesto da bi dodal novega.

To upošteva nastavitve anket na spletnem mestu: če je glasovanje omejeno samo na prijavljene uporabnike, je glas z le anonUserId zavrnjen, anonimni glasovi pa so omejeni glede na hitrost na IP na anketo.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |

## Odgovor

Vrne: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreatePollVoteResponse.php)

## Primer

[inline-code-attrs-start title = 'Primer createPollVote'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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