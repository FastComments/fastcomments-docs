테넌트에 구성된 웹훅을 나열합니다. 대시보드에서 관리되는 항목과 API 구독이 모두 포함됩니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| event | string | query | 아니요 |  |
| domain | string | query | 아니요 |  |
| source | string | query | 아니요 |  |
| skip | number | query | 아니요 |  |

## 응답

반환값: `GetWebhooksResponse`

## 예제

[inline-code-attrs-start title = 'getWebhooks 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final event = ; // WebhookEventName | 
final domain = domain_example; // String | 
final source_ = ; // WebhookSource | 
final skip = 1.2; // double | 

try {
    final result = api_instance.getWebhooks(tenantId, GetWebhooksOptions(event: event, domain: domain, source_: source_, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getWebhooks: $e\n');
}
[inline-code-end]