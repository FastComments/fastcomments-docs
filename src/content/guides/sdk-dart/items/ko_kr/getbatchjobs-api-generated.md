테넌트의 배치 작업(가져오기, 내보내기, 페이지 마이그레이션 등), 최신 항목부터 표시됩니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| type | string | query | 아니요 | 이 타입의 작업만 조회합니다. 예: migrate-pages. |
| status | string | query | 아니요 | 이 상태의 작업만 조회합니다: requested, running, success 또는 failed. |
| skip | integer | query | 아니요 | 페이징을 위해 건너뛸 작업 수입니다. |

## 응답

반환: `GetBatchJobsAPIResponse`

## 예제

[inline-code-attrs-start title = 'getBatchJobs 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | 이 타입의 작업만 조회합니다. 예: migrate-pages.
final status = status_example; // String | 이 상태의 작업만 조회합니다: requested, running, success 또는 failed.
final skip = 56; // int | 페이징을 위해 건너뛸 작업 수입니다.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]