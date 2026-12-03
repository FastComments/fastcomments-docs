Отдельные голоса, из которых складываются итоги одного опроса, начиная с самых старых.

Опрос принадлежит комментарию, поэтому голоса всегда читаются по одному опросу за раз — commentId является обязательным. Это позволяет каждому запросу использовать уже существующие индексы коллекции.

Соблюдает настройки приватности опроса: голоса анонимного опроса нельзя прочитать (poll-anonymous), ни здесь, ни по id.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | query | Да |  |
| voterId | string | query | Нет |  |
| optionId | string | query | Нет |  |
| skip | integer | query | Нет |  |

## Ответ

Возвращает: `GetPollVotesResponse`

## Пример

[inline-code-attrs-start title = 'Пример getPollVotes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Настройте авторизацию по API-ключу: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// раскомментируйте ниже, чтобы задать префикс (например, Bearer) для API-ключа, если необходимо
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