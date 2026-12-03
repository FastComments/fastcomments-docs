Kdo je glasoval za katero možnost. Anonimne ankete nikoli ne vrnejo odgovora, ankete samo za skrbnike pa odgovorijo le za skrbnika ali moderatorja.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| commentId | string | path | Da |  |
| urlId | string | query | Ne |  |
| page | integer | query | Ne |  |
| search | string | query | Ne |  |
| sso | string | query | Ne |  |

## Odziv

Vrne: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVoterNamesSuccessResponse.php)

## Primer

[inline-code-attrs-start title = 'Primer getPollVoters'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Če želite uporabiti prilagojen http odjemalec, podajte svojega, ki implementira `GuzzleHttp\ClientInterface`.
    // To je neobvezno, `GuzzleHttp\Client` bo uporabljen kot privzeti.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$comment_id = 'comment_id_example'; // string
$options = [
    'url_id' => 'url_id_example', // string
    'page' => 56, // int
    'search' => 'search_example', // string
    'sso' => 'sso_example', // string
];


try {
    $result = $apiInstance->getPollVoters($tenant_id, $comment_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->getPollVoters: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]