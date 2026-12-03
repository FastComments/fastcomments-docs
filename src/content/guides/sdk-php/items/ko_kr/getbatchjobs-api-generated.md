테넌트의 배치 작업(가져오기, 내보내기, 페이지 마이그레이션 등), 최신 항목부터 표시됩니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| type | string | query | 아니요 | 이 타입의 작업만 조회합니다. 예: migrate-pages. |
| status | string | query | 아니요 | 이 상태의 작업만 조회합니다: requested, running, success 또는 failed. |
| skip | integer | query | 아니요 | 페이징을 위해 건너뛸 작업 수입니다. |

## 응답

반환값: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## 예제

[inline-code-attrs-start title = 'getBatchJobs 예제'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// API 키 인증 구성: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// 필요한 경우 아래 주석을 해제하여 API 키에 접두사(예: Bearer)를 설정하세요
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // 사용자 지정 HTTP 클라이언트를 사용하려면 `GuzzleHttp\ClientInterface`를 구현하는 클라이언트를 전달하세요.
    // 이는 선택 사항이며, 기본값으로 `GuzzleHttp\Client`가 사용됩니다.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$options = [
    'type' => 'type_example', // string | 이 타입의 작업만 조회합니다. 예: migrate-pages.
    'status' => 'status_example', // string | 이 상태의 작업만 조회합니다: requested, running, success 또는 failed.
    'skip' => 56, // int | 페이징을 위해 건너뛸 작업 수입니다.
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getBatchJobs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]