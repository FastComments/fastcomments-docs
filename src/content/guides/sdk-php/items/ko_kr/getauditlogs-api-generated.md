## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 | 감사 로그를 읽어올 테넌트입니다. |
| limit | integer | query | 아니요 | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다. |
| skip | integer | query | 아니요 | 페이징을 위해 건너뛸 로그 수입니다. |
| order | string | query | 아니요 | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다. |
| after | integer | query | 아니요 |  |
| before | integer | query | 아니요 |  |
| username | string | query | 아니요 | 이 사용자 이름으로 수행된 이벤트만 반환합니다. |
| ip | string | query | 아니요 | 이 IP 주소의 이벤트만 반환합니다. |
| crudType | string | query | 아니요 | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login. |
| resourceName | string | query | 아니요 | 이 리소스에 대한 이벤트만 반환합니다(예: User 또는 Moderator). |
| targetId | string | query | 아니요 | 영향을 받은 객체가 이 id를 가진 이벤트만 반환합니다. |
| target | string | query | 아니요 | 영향을 받은 객체의 라벨(예: 사용자 이름 또는 이메일)에 대한 대소문자 구분 없는 부분 문자열 일치입니다. |
| includeManagedTenants | boolean | query | 아니요 | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다. |

## 응답

반환값: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## 예제

[inline-code-attrs-start title = 'getAuditLogs 예제'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// API 키 인증 설정: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// 필요한 경우 아래 주석을 해제하여 API 키 접두사(예: Bearer)를 설정하세요
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // 사용자 지정 http 클라이언트를 사용하려면 `GuzzleHttp\ClientInterface`를 구현하는 클라이언트를 전달하세요.
    // 이는 선택 사항이며, 기본값으로 `GuzzleHttp\Client`가 사용됩니다.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string | 감사 로그를 읽어올 테넌트입니다.
$options = [
    'limit' => 56, // int | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다.
    'skip' => 56, // int | 페이징을 위해 건너뛸 로그 수입니다.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다.
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | 이 사용자 이름으로 수행된 이벤트만 반환합니다.
    'ip' => 'ip_example', // string | 이 IP 주소의 이벤트만 반환합니다.
    'crud_type' => 'crud_type_example', // string | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login.
    'resource_name' => 'resource_name_example', // string | 이 리소스에 대한 이벤트만 반환합니다(예: User 또는 Moderator).
    'target_id' => 'target_id_example', // string | 영향을 받은 객체가 이 id를 가진 이벤트만 반환합니다.
    'target' => 'target_example', // string | 영향을 받은 객체의 라벨(예: 사용자 이름 또는 이메일)에 대한 대소문자 구분 없는 부분 문자열 일치입니다.
    'include_managed_tenants' => True, // bool | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]