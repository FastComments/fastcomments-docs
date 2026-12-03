İnsan kaydı olmadan bir AI ajanı için yeni bir deneme hesabı oluşturur. Bu çağrıyı yapmak için API anahtarı gerekmez.

Yanıt, kiracı (tenant) kimliğini, REST API ve MCP sunucusuna karşı hemen çalışacak bir API anahtarını ve bir talep (claim) URL'si içerir. Talep URL'sini, sizin için çalışan insana verin: FastComments'a giriş yapmışken bu URL'yi açmak hesabı ona bağlar. Talep edilmemiş hesaplar ve anahtarları, oluşturulduktan 72 saat sonra silinir. Talep edilene kadar, hesap standart deneme sınırlarına sahiptir.

## Yanıt

Döndürür: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Örnek

[inline-code-attrs-start title = 'createAgentTenant Örneği'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Özel bir http istemcisi kullanmak isterseniz, `GuzzleHttp\ClientInterface` uygulayan istemcinizi iletin.
    // Bu isteğe bağlıdır, varsayılan olarak `GuzzleHttp\Client` kullanılacaktır.
    new GuzzleHttp\Client()
);

$create_agent_tenant_body = new \FastComments\Client\Model\CreateAgentTenantBody(); // \FastComments\Client\Model\CreateAgentTenantBody


try {
    $result = $apiInstance->createAgentTenant($create_agent_tenant_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createAgentTenant: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]