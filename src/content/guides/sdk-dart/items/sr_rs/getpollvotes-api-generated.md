Појединачни гласови који стоје иза укупних резултата једне анкете, од најстаријих ка најновијим.

Анкета припада коментару, тако да се гласови увек читају за једну анкету истовремено - commentId је обавезан. Тиме
сваки упит остаје на индексима које колекција већ има.

Поштује приватност анкете: гласови анонимне анкете се не могу читати (poll-anonymous), ни овде ни према id-ју.

## Параметри

| Назив | Тип | Локација | Обавезан | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | query | Да |  |
| voterId | string | query | Не |  |
| optionId | string | query | Не |  |
| skip | integer | query | Не |  |

## Одговор

Враћа: `GetPollVotesResponse`

## Пример

[inline-code-attrs-start title = 'Пример за getPollVotes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Конфигуриши API кључ ауторизацију: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// укључи испод да подесиш префикс (нпр. Bearer) за API кључ, ако је потребно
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