## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak | Tenant, dla którego mają zostać odczytane dzienniki audytu. |
| limit | integer | query | Nie | Ile dzienników zwrócić. Maksymalnie 10000, domyślnie 1000. |
| skip | integer | query | Nie | Ile dzienników pominąć, dla stronicowania. |
| order | string | query | Nie | Kierunek sortowania według czasu zdarzenia. Domyślnie DESC (od najnowszych). |
| after | integer | query | Nie |  |
| before | integer | query | Nie |  |
| username | string | query | Nie | Zwróć tylko zdarzenia wykonane przez tego użytkownika. |
| ip | string | query | Nie | Zwróć tylko zdarzenia z tego adresu IP. |
| crudType | string | query | Nie | Zwróć tylko zdarzenia tego typu: c, r, u, d lub login. |
| resourceName | string | query | Nie | Zwróć tylko zdarzenia dla tego zasobu, np. User lub Moderator. |
| targetId | string | query | Nie | Zwróć tylko zdarzenia, których dotknięty obiekt ma to id. |
| target | string | query | Nie | Dopasowanie podciągu bez rozróżniania wielkości liter na etykiecie dotkniętego obiektu, np. nazwa użytkownika lub e-mail. |
| includeManagedTenants | boolean | query | Nie | Zwróć także zdarzenia z tenantów zarządzanych przez ten tenant. |

## Odpowiedź

Zwraca: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Przykład

[inline-code-attrs-start title = 'Przykład getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Tenant, dla którego mają zostać odczytane dzienniki audytu.
$options = [
    'limit' => 56, // int | Ile dzienników zwrócić. Maksymalnie 10000, domyślnie 1000.
    'skip' => 56, // int | Ile dzienników pominąć, dla stronicowania.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Kierunek sortowania według czasu zdarzenia. Domyślnie DESC (od najnowszych).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Zwróć tylko zdarzenia wykonane przez tego użytkownika.
    'ip' => 'ip_example', // string | Zwróć tylko zdarzenia z tego adresu IP.
    'crud_type' => 'crud_type_example', // string | Zwróć tylko zdarzenia tego typu: c, r, u, d lub login.
    'resource_name' => 'resource_name_example', // string | Zwróć tylko zdarzenia dla tego zasobu, np. User lub Moderator.
    'target_id' => 'target_id_example', // string | Zwróć tylko zdarzenia, których dotknięty obiekt ma to id.
    'target' => 'target_example', // string | Dopasowanie podciągu bez rozróżniania wielkości liter na etykiecie dotkniętego obiektu, np. nazwa użytkownika lub e-mail.
    'include_managed_tenants' => True, // bool | Zwróć także zdarzenia z tenantów zarządzanych przez ten tenant.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]