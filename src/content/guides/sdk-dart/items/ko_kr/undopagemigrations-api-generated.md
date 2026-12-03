하나의 migrate-pages 작업에서 모든 마이그레이션을 되돌리는 배치 작업을 큐에 추가합니다. 최신 항목부터 역순으로 처리됩니다. 90일 동안 사용할 수 있습니다.
마이그레이션 이후 변경된 레코드는 그대로 유지되므로, 이후의 편집 내용이 덮어써지지 않습니다.
복원/건너뜀 횟수를 확인하려면 GET /api/v1/batch-jobs/{batchJobId}를 폴링하세요.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| undoId | string | path | 예 |  |

## 응답

반환: `QueuePageMigrationJobAPIResponse`

## 예시

[inline-code-attrs-start title = 'undoPageMigrations 예시'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final undoId = undoId_example; // String | 

try {
    final result = api_instance.undoPageMigrations(tenantId, undoId);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->undoPageMigrations: $e\n');
}
[inline-code-end]