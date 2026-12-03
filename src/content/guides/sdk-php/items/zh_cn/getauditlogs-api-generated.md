## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要读取审计日志的租户。 |
| limit | integer | query | 否 | 返回多少条日志。最大 10000，默认 1000。 |
| skip | integer | query | 否 | 跳过多少条日志，用于分页。 |
| order | string | query | 否 | 事件时间的排序方向。默认为 DESC（最新优先）。 |
| after | integer | query | 否 |  |
| before | integer | query | 否 |  |
| username | string | query | 否 | 仅返回由该用户名执行的事件。 |
| ip | string | query | 否 | 仅返回来自该 IP 地址的事件。 |
| crudType | string | query | 否 | 仅返回该类型的事件：c、r、u、d 或 login。 |
| resourceName | string | query | 否 | 仅返回该资源的事件，例如 User 或 Moderator。 |
| targetId | string | query | 否 | 仅返回受影响对象具有此 id 的事件。 |
| target | string | query | 否 | 对受影响对象的标签（例如用户名或电子邮件）进行不区分大小写的子字符串匹配。 |
| includeManagedTenants | boolean | query | 否 | 同时返回该租户所管理的租户的事件。 |

## 响应

返回：[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## 示例

[inline-code-attrs-start title = 'getAuditLogs 示例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// 配置 API 密钥授权：api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// 如有需要，取消下方注释以设置 API 密钥前缀（例如 Bearer）
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // 如果你想使用自定义 http 客户端，请传入实现了 `GuzzleHttp\ClientInterface` 的客户端。
    // 这是可选的，默认将使用 `GuzzleHttp\Client`。
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string | 要读取审计日志的租户。
$options = [
    'limit' => 56, // int | 返回多少条日志。最大 10000，默认 1000。
    'skip' => 56, // int | 跳过多少条日志，用于分页。
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | 事件时间的排序方向。默认为 DESC（最新优先）。
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | 仅返回由该用户名执行的事件。
    'ip' => 'ip_example', // string | 仅返回来自该 IP 地址的事件。
    'crud_type' => 'crud_type_example', // string | 仅返回该类型的事件：c、r、u、d 或 login。
    'resource_name' => 'resource_name_example', // string | 仅返回该资源的事件，例如 User 或 Moderator。
    'target_id' => 'target_id_example', // string | 仅返回受影响对象具有此 id 的事件。
    'target' => 'target_example', // string | 对受影响对象的标签（例如用户名或电子邮件）进行不区分大小写的子字符串匹配。
    'include_managed_tenants' => True, // bool | 同时返回该租户所管理的租户的事件。
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]