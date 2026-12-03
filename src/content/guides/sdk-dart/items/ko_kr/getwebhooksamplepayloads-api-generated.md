웹훅 전달 형식과 정확히 동일한 모양의 최근 댓글로, 통합 기능 구축(예: Zapier 샘플 데이터)에 사용됩니다. 모든 이벤트는 동일한 댓글 객체를 전달하므로 `event`는 유효하기만 하면 됩니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| event | string | query | 아니요 |  |
| limit | number | query | 아니요 |  |

## 응답

반환: `GetWebhookSamplePayloadsResponse`

## 예제

[inline-code-attrs-start title = 'getWebhookSamplePayloads 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final event = ; // WebhookEventName | 
final limit = 1.2; // double | 

try {
    final result = api_instance.getWebhookSamplePayloads(tenantId, GetWebhookSamplePayloadsOptions(event: event, limit: limit));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getWebhookSamplePayloads: $e\n');
}
[inline-code-end]