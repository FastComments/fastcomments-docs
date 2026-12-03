Webhook配信とまったく同じ形式の最近のコメント。統合の構築(例: Zapierのサンプルデータ)に使用できます。すべてのイベントが同じコメントオブジェクトを配信するため、`event` は有効であるだけで構いません。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| event | string | query | いいえ |  |
| limit | number | query | いいえ |  |

## レスポンス

戻り値: `GetWebhookSamplePayloadsResponse`

## 例

[inline-code-attrs-start title = 'getWebhookSamplePayloads の例'; type = ''; isFunctional = false; inline-code-attrs-end]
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