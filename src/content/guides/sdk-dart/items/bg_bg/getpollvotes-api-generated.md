Отделните гласове зад резултатите от една анкета, най-старите първи.

Анкетата принадлежи към коментар, така че гласовете винаги се четат по една анкета наведнъж - commentId е задължителен. Това
поддържа всяка заявка върху индексите, които колекцията вече има.

Спазва поверителността на анкетата: гласовете на анонимна анкета не могат да бъдат прочетени (poll-anonymous), нито тук, нито по id.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | query | Да |  |
| voterId | string | query | Не |  |
| optionId | string | query | Не |  |
| skip | integer | query | Не |  |

## Отговор

Връща: `GetPollVotesResponse`

## Пример

[inline-code-attrs-start title = 'Пример за getPollVotes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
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