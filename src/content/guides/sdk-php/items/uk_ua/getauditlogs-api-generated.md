## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так | Орендар, для якого читати журнали аудиту. |
| limit | integer | query | Ні | Скільки записів журналу повертати. Максимум 10000, за замовчуванням 1000. |
| skip | integer | query | Ні | Скільки записів журналу пропустити, для посторінкового перегляду. |
| order | string | query | Ні | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші). |
| after | integer | query | Ні |  |
| before | integer | query | Ні |  |
| username | string | query | Ні | Повертати лише події, виконані цим іменем користувача. |
| ip | string | query | Ні | Повертати лише події з цієї IP-адреси. |
| crudType | string | query | Ні | Повертати лише події цього типу: c, r, u, d або login. |
| resourceName | string | query | Ні | Повертати лише події для цього ресурсу, напр. User або Moderator. |
| targetId | string | query | Ні | Повертати лише події, об'єкт впливу яких має цей id. |
| target | string | query | Ні | Пошук підрядка без урахування регістру в мітці об'єкта впливу, напр. ім'я користувача або email. |
| includeManagedTenants | boolean | query | Ні | Також повертати події з орендарів, якими керує цей орендар. |

## Відповідь

Повертає: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Приклад

[inline-code-attrs-start title = 'Приклад getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Орендар, для якого читати журнали аудиту.
$options = [
    'limit' => 56, // int | Скільки записів журналу повертати. Максимум 10000, за замовчуванням 1000.
    'skip' => 56, // int | Скільки записів журналу пропустити, для посторінкового перегляду.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Повертати лише події, виконані цим іменем користувача.
    'ip' => 'ip_example', // string | Повертати лише події з цієї IP-адреси.
    'crud_type' => 'crud_type_example', // string | Повертати лише події цього типу: c, r, u, d або login.
    'resource_name' => 'resource_name_example', // string | Повертати лише події для цього ресурсу, напр. User або Moderator.
    'target_id' => 'target_id_example', // string | Повертати лише події, об'єкт впливу яких має цей id.
    'target' => 'target_example', // string | Пошук підрядка без урахування регістру в мітці об'єкта впливу, напр. ім'я користувача або email.
    'include_managed_tenants' => True, // bool | Також повертати події з орендарів, якими керує цей орендар.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]