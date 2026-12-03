Verilen yorumları widget yerel diline çevirir. Yalnızca eşleşen widget özelleştirme kuralında Comment Translation ayarı Automatic veya Manual olarak yapıldığında kullanılabilir.

## Parametreler

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | path | Yes |  |
| urlId | string | query | Yes |  |
| sso | string | query | No |  |
| locale | string | query | No |  |

## Yanıt

Döndürür: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CommentTranslationsResponse.php)

## Örnek

[inline-code-attrs-start title = 'translateComments Örneği'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Özel bir http client kullanmak isterseniz, `GuzzleHttp\ClientInterface` uygulayan client\'ınızı iletin.
    // Bu isteğe bağlıdır, varsayılan olarak `GuzzleHttp\Client` kullanılacaktır.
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