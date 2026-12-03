## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Наемателят (tenant), за когото да се прочетат одитните записи. |
| limit | integer | query | Не | Колко записи да се върнат. Максимум 10000, по подразбиране 1000. |
| skip | integer | query | Не | Колко записи да се пропуснат, за странициране. |
| order | string | query | Не | Посока на сортиране по времето на събитието. По подразбиране DESC (първо най-новите). |
| after | integer | query | Не |  |
| before | integer | query | Не |  |
| username | string | query | Не | Да се върнат само събития, извършени от този потребител. |
| ip | string | query | Не | Да се върнат само събития от този IP адрес. |
| crudType | string | query | Не | Да се върнат само събития от този тип: c, r, u, d или login. |
| resourceName | string | query | Не | Да се върнат само събития за този ресурс, напр. User или Moderator. |
| targetId | string | query | Не | Да се върнат само събития, чийто засегнат обект има този идентификатор. |
| target | string | query | Не | Сравнение без отчитане на главни/малки букви по етикета на засегнатия обект, напр. потребителско име или имейл. |
| includeManagedTenants | boolean | query | Не | Да се върнат също събития от наематели, които този наемател управлява. |

## Отговор

Връща: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример за getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Наемателят, за когото да се прочетат одитните записи.
$options = [
    'limit' => 56, // int | Колко записи да се върнат. Максимум 10000, по подразбиране 1000.
    'skip' => 56, // int | Колко записи да се пропуснат, за странициране.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Посока на сортиране по времето на събитието. По подразбиране DESC (първо най-новите).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Да се върнат само събития, извършени от този потребител.
    'ip' => 'ip_example', // string | Да се върнат само събития от този IP адрес.
    'crud_type' => 'crud_type_example', // string | Да се върнат само събития от този тип: c, r, u, d или login.
    'resource_name' => 'resource_name_example', // string | Да се върнат само събития за този ресурс, напр. User или Moderator.
    'target_id' => 'target_id_example', // string | Да се върнат само събития, чийто засегнат обект има този идентификатор.
    'target' => 'target_example', // string | Сравнение без отчитане на главни/малки букви по етикета на засегнатия обект, напр. потребителско име или имейл.
    'include_managed_tenants' => True, // bool | Да се върнат също събития от наематели, които този наемател управлява.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]