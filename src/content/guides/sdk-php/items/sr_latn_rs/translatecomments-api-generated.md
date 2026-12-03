Prevodi date komentare na jezik vidžeta. Dostupno samo kada odgovarajuće pravilo prilagođavanja vidžeta ima Comment Translation podešeno na Automatic ili Manual.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| urlId | string | query | Da |  |
| sso | string | query | Ne |  |
| locale | string | query | Ne |  |

## Odgovor

Vraća: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CommentTranslationsResponse.php)

## Primer

[inline-code-attrs-start title = 'translateComments primer'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Ako želite da koristite prilagođeni http klijent, prosledite svoj klijent koji implementira `GuzzleHttp\ClientInterface`.
    // Ovo je opcionalno, `GuzzleHttp\Client` će se koristiti kao podrazumevani.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$comment_translations_request = new \FastComments\Client\Model\CommentTranslationsRequest(); // \FastComments\Client\Model\CommentTranslationsRequest
$options = [
    'sso' => 'sso_example', // string
    'locale' => 'locale_example', // string
];


try {
    $result = $apiInstance->translateComments($tenant_id, $url_id, $comment_translations_request, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->translateComments: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]