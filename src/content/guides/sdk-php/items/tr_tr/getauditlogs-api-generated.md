## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet | Denetim kayıtlarının okunacağı kiracı. |
| limit | integer | query | Hayır | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000. |
| skip | integer | query | Hayır | Sayfalama için kaç kaydın atlanacağı. |
| order | string | query | Hayır | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeniden eskiye). |
| after | integer | query | Hayır |  |
| before | integer | query | Hayır |  |
| username | string | query | Hayır | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndür. |
| ip | string | query | Hayır | Yalnızca bu IP adresinden gelen olayları döndür. |
| crudType | string | query | Hayır | Yalnızca bu türdeki olayları döndür: c, r, u, d veya login. |
| resourceName | string | query | Hayır | Yalnızca bu kaynakla ilgili olayları döndür, örn. User veya Moderator. |
| targetId | string | query | Hayır | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndür. |
| target | string | query | Hayır | Etkilenen nesnenin etiketi üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta. |
| includeManagedTenants | boolean | query | Hayır | Bu kiracının yönettiği kiracılardan gelen olayları da döndür. |

## Yanıt

Döndürür: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Örnek

[inline-code-attrs-start title = 'getAuditLogs Örneği'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// API anahtarı yetkilendirmesini yapılandır: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Gerekirse API anahtarı için önek (örn. Bearer) ayarlamak üzere aşağıdakinin yorumunu kaldırın
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Özel bir http istemcisi kullanmak istiyorsanız, `GuzzleHttp\ClientInterface` uygulayan istemcinizi iletin.
    // Bu isteğe bağlıdır, varsayılan olarak `GuzzleHttp\Client` kullanılacaktır.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string | Denetim kayıtlarının okunacağı kiracı.
$options = [
    'limit' => 56, // int | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000.
    'skip' => 56, // int | Sayfalama için kaç kaydın atlanacağı.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeniden eskiye).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndür.
    'ip' => 'ip_example', // string | Yalnızca bu IP adresinden gelen olayları döndür.
    'crud_type' => 'crud_type_example', // string | Yalnızca bu türdeki olayları döndür: c, r, u, d veya login.
    'resource_name' => 'resource_name_example', // string | Yalnızca bu kaynakla ilgili olayları döndür, örn. User veya Moderator.
    'target_id' => 'target_id_example', // string | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndür.
    'target' => 'target_example', // string | Etkilenen nesnenin etiketi üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta.
    'include_managed_tenants' => True, // bool | Bu kiracının yönettiği kiracılardan gelen olayları da döndür.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]