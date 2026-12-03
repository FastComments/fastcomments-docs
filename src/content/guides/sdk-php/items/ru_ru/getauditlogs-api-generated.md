## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Арендатор (tenant), для которого читаются журналы аудита. |
| limit | integer | query | Нет | Сколько записей журнала вернуть. Максимум 10000, по умолчанию 1000. |
| skip | integer | query | Нет | Сколько записей пропустить, для постраничного вывода. |
| order | string | query | Нет | Направление сортировки по времени события. По умолчанию DESC (сначала новые). |
| after | integer | query | Нет |  |
| before | integer | query | Нет |  |
| username | string | query | Нет | Возвращать только события, выполненные этим именем пользователя. |
| ip | string | query | Нет | Возвращать только события с этого IP-адреса. |
| crudType | string | query | Нет | Возвращать только события этого типа: c, r, u, d или login. |
| resourceName | string | query | Нет | Возвращать только события для этого ресурса, например User или Moderator. |
| targetId | string | query | Нет | Возвращать только события, у которых затронутый объект имеет этот id. |
| target | string | query | Нет | Поиск подстроки без учёта регистра в метке затронутого объекта, например имя пользователя или email. |
| includeManagedTenants | boolean | query | Нет | Также возвращать события от арендаторов, которыми управляет этот арендатор. |

## Ответ

Возвращает: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Арендатор, для которого читаются журналы аудита.
$options = [
    'limit' => 56, // int | Сколько записей журнала вернуть. Максимум 10000, по умолчанию 1000.
    'skip' => 56, // int | Сколько записей пропустить, для постраничного вывода.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Направление сортировки по времени события. По умолчанию DESC (сначала новые).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Возвращать только события, выполненные этим именем пользователя.
    'ip' => 'ip_example', // string | Возвращать только события с этого IP-адреса.
    'crud_type' => 'crud_type_example', // string | Возвращать только события этого типа: c, r, u, d или login.
    'resource_name' => 'resource_name_example', // string | Возвращать только события для этого ресурса, например User или Moderator.
    'target_id' => 'target_id_example', // string | Возвращать только события, у которых затронутый объект имеет этот id.
    'target' => 'target_example', // string | Поиск подстроки без учёта регистра в метке затронутого объекта, например имя пользователя или email.
    'include_managed_tenants' => True, // bool | Также возвращать события от арендаторов, которыми управляет этот арендатор.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]