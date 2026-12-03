## Parametri

| Ime | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Tenant za koji se čitaju audit logovi. |
| limit | integer | query | Ne | Koliko logova da se vrati. Maksimum 10000, podrazumevano 1000. |
| skip | integer | query | Ne | Koliko logova da se preskoči, za paginaciju. |
| order | string | query | Ne | Smer sortiranja po vremenu događaja. Podrazumevano DESC (prvo najnoviji). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vrati samo događaje koje je izvršio ovaj korisnik. |
| ip | string | query | Ne | Vrati samo događaje sa ove IP adrese. |
| crudType | string | query | Ne | Vrati samo događaje ovog tipa: c, r, u, d ili login. |
| resourceName | string | query | Ne | Vrati samo događaje za ovaj resurs, npr. User ili Moderator. |
| targetId | string | query | Ne | Vrati samo događaje čiji pogođeni objekat ima ovaj id. |
| target | string | query | Ne | Pretraga podniza bez razlikovanja velikih i malih slova na oznaci pogođenog objekta, npr. korisničko ime ili email. |
| includeManagedTenants | boolean | query | Ne | Takođe vrati događaje iz tenanta koje ovaj tenant upravlja. |

## Odgovor

Vraća: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Primer

[inline-code-attrs-start title = 'getAuditLogs Primer'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Tenant za koji se čitaju audit logovi.
$options = [
    'limit' => 56, // int | Koliko logova da se vrati. Maksimum 10000, podrazumevano 1000.
    'skip' => 56, // int | Koliko logova da se preskoči, za paginaciju.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Smer sortiranja po vremenu događaja. Podrazumevano DESC (prvo najnoviji).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Vrati samo događaje koje je izvršio ovaj korisnik.
    'ip' => 'ip_example', // string | Vrati samo događaje sa ove IP adrese.
    'crud_type' => 'crud_type_example', // string | Vrati samo događaje ovog tipa: c, r, u, d ili login.
    'resource_name' => 'resource_name_example', // string | Vrati samo događaje za ovaj resurs, npr. User ili Moderator.
    'target_id' => 'target_id_example', // string | Vrati samo događaje čiji pogođeni objekat ima ovaj id.
    'target' => 'target_example', // string | Pretraga podniza bez razlikovanja velikih i malih slova na oznaci pogođenog objekta, npr. korisničko ime ili email.
    'include_managed_tenants' => True, // bool | Takođe vrati događaje iz tenanta koje ovaj tenant upravlja.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]