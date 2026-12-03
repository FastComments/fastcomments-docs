## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Najemnik, za katerega želimo prebrati revizijske dnevnike. |
| limit | integer | query | Ne | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000. |
| skip | integer | query | Ne | Koliko dnevnikov preskočiti, za straničenje. |
| order | string | query | Ne | Smer razvrščanja po času dogodka. Privzeto DESC (najprej najnovejši). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vrni samo dogodke, ki jih je izvedel ta uporabnik. |
| ip | string | query | Ne | Vrni samo dogodke s tega IP naslova. |
| crudType | string | query | Ne | Vrni samo dogodke te vrste: c, r, u, d ali login. |
| resourceName | string | query | Ne | Vrni samo dogodke za ta vir, npr. User ali Moderator. |
| targetId | string | query | Ne | Vrni samo dogodke, kjer ima prizadeti objekt ta id. |
| target | string | query | Ne | Neobčutljivo na velikost črk ujemanje podniza na oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta. |
| includeManagedTenants | boolean | query | Ne | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja. |

## Odgovor

Vrne: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Primer

[inline-code-attrs-start title = 'Primer getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Najemnik, za katerega želimo prebrati revizijske dnevnike.
$options = [
    'limit' => 56, // int | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000.
    'skip' => 56, // int | Koliko dnevnikov preskočiti, za straničenje.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Smer razvrščanja po času dogodka. Privzeto DESC (najprej najnovejši).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Vrni samo dogodke, ki jih je izvedel ta uporabnik.
    'ip' => 'ip_example', // string | Vrni samo dogodke s tega IP naslova.
    'crud_type' => 'crud_type_example', // string | Vrni samo dogodke te vrste: c, r, u, d ali login.
    'resource_name' => 'resource_name_example', // string | Vrni samo dogodke za ta vir, npr. User ali Moderator.
    'target_id' => 'target_id_example', // string | Vrni samo dogodke, kjer ima prizadeti objekt ta id.
    'target' => 'target_example', // string | Neobčutljivo na velikost črk ujemanje podniza na oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta.
    'include_managed_tenants' => True, // bool | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]