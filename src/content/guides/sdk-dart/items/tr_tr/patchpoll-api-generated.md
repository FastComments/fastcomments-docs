Bir anketi, sayaçlarını koruyarak yerinde düzenleyin: soruyu değiştirin, bir seçeneği yeniden adlandırın, kapatın veya yeniden açın ya da seçmenleri kimlerin görebileceğini değiştirin. Seçeneklere id ile erişilir - eklemek, kaldırmak veya sıralamak için tam listeyi PUT ile gönderin.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| commentId | string | path | Evet |  |

## Yanıt

Döndürür: `SavePollResponse`

## Örnek

[inline-code-attrs-start title = 'patchPoll Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPatch = CommentPollPatch(); // CommentPollPatch | 

try {
    final result = api_instance.patchPoll(tenantId, commentId, commentPollPatch);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->patchPoll: $e\n');
}
[inline-code-end]