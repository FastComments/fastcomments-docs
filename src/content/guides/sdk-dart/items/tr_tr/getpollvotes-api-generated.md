Bir anketin toplamlarını oluşturan bireysel oylar, eskiden yeniye doğru sıralı.

Bir anket bir yoruma aittir, bu nedenle oylar her zaman tek bir anket için okunur - commentId zorunludur. Bu, her sorgunun koleksiyonun zaten sahip olduğu indeksleri kullanmasını sağlar.

Anketin gizlilik ayarına uyar: anonim bir anketin oyları okunamaz (poll-anonymous), ne burada ne de id ile.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| commentId | string | query | Evet |  |
| voterId | string | query | Hayır |  |
| optionId | string | query | Hayır |  |
| skip | integer | query | Hayır |  |

## Yanıt

Döndürür: `GetPollVotesResponse`

## Örnek

[inline-code-attrs-start title = 'getPollVotes Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO API key yetkilendirmesini yapılandırın: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// gerekirse API key için önek (örn. Bearer) ayarlamak üzere aşağıdakinin yorumunu kaldırın
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final voterId = voterId_example; // String | 
final optionId = optionId_example; // String | 
final skip = 56; // int | 

try {
    final result = api_instance.getPollVotes(tenantId, commentId, GetPollVotesOptions(voterId: voterId, optionId: optionId, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPollVotes: $e\n');
}
[inline-code-end]