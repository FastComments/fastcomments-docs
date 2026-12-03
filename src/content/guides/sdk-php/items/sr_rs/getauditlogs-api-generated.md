## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Тенант за чије се евиденције ревизије читају. |
| limit | integer | query | Не | Колико евиденција вратити. Максимум 10000, подразумевано 1000. |
| skip | integer | query | Не | Колико евиденција прескочити, за пагинацију. |
| order | string | query | Не | Смер сортирања по времену догађаја. Подразумевано DESC (најновији прво). |
| after | integer | query | Не |  |
| before | integer | query | Не |  |
| username | string | query | Не | Вратити само догађаје које је извршио овај корисник. |
| ip | string | query | Не | Вратити само догађаје са ове IP адресе. |
| crudType | string | query | Не | Вратити само догађаје овог типа: c, r, u, d или login. |
| resourceName | string | query | Не | Вратити само догађаје за овај ресурс, нпр. User или Moderator. |
| targetId | string | query | Не | Вратити само догађаје чији погођени објекат има овај id. |
| target | string | query | Не | Подударање подстринга без разликовања великих и малих слова на ознаки погођеног објекта, нпр. корисничко име или имејл. |
| includeManagedTenants | boolean | query | Не | Вратити и догађаје из тенаната којима овај тенант управља. |

## Одговор

Враћа: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Пример

[inline-code-attrs-start title = 'getAuditLogs пример'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Тенант за чије се евиденције ревизије читају.
$options = [
    'limit' => 56, // int | Колико евиденција вратити. Максимум 10000, подразумевано 1000.
    'skip' => 56, // int | Колико евиденција прескочити, за пагинацију.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Смер сортирања по времену догађаја. Подразумевано DESC (најновији прво).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Вратити само догађаје које је извршио овај корисник.
    'ip' => 'ip_example', // string | Вратити само догађаје са ове IP адресе.
    'crud_type' => 'crud_type_example', // string | Вратити само догађаје овог типа: c, r, u, d или login.
    'resource_name' => 'resource_name_example', // string | Вратити само догађаје за овај ресурс, нпр. User или Moderator.
    'target_id' => 'target_id_example', // string | Вратити само догађаје чији погођени објекат има овај id.
    'target' => 'target_example', // string | Подударање подстринга без разликовања великих и малих слова на ознаки погођеног објекта, нпр. корисничко име или имејл.
    'include_managed_tenants' => True, // bool | Вратити и догађаје из тенаната којима овај тенант управља.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]