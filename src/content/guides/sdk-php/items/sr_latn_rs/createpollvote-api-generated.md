Zapišite glas u anketi ili premestite postojeći glas na drugu opciju. Glasac ima najviše jedan glas po
anketi, tako da ponovni poziv za istog glasača premešta njegov glas, a ne dodaje novi.

Ovo poštuje podešavanja ankete sajta: ako je glasanje dozvoljeno samo prijavljenim korisnicima, glas sa samo
anonUserId se odbija, a anonimni glasovi su ograničeni po IP adresi po anketi.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |

## Odgovor

Vraća: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreatePollVoteResponse.php)

## Primer

[inline-code-attrs-start title = 'createPollVote primer'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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