Bir ankette oy verin veya mevcut bir oyu farklı bir seçeneğe taşıyın. Bir seçmenin anket başına en fazla bir oyu vardır, bu nedenle aynı seçmen için bu çağrının tekrar yapılması yeni bir oy eklemek yerine oyunu taşır.

Bu, sitenin anket ayarlarına uyar: oy verme yalnızca giriş yapmış kullanıcılarla sınırlıysa, yalnızca anonim bir anonUserId içeren oy reddedilir ve anonim oylar IP başına anket başına hız sınırına tabidir.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |

## Yanıt

Döndürür: `CreatePollVoteResponse`

## Örnek

[inline-code-attrs-start title = 'createPollVote Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final createPollVoteBody = CreatePollVoteBody(); // CreatePollVoteBody | 

try {
    final result = api_instance.createPollVote(tenantId, createPollVoteBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createPollVote: $e\n');
}
[inline-code-end]