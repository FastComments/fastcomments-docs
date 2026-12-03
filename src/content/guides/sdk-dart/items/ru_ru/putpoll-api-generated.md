Прикрепите опрос к комментарию или задайте полное состояние опроса, который уже есть.

Опции сопоставляются по id: опция, отправленная с id существующей опции, сохраняет свои голоса (и получает новую метку и позицию), опция без id добавляется, а существующие опции, отсутствующие в списке, удаляются вместе с отданными за них голосами.

Если не сохранить ни один существующий id опции в опросе, у которого есть голоса, все они будут удалены, поэтому требуется replaceVotes=true.

## Параметры

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | path | Да |  |
| replaceVotes | boolean | query | Нет |  |

## Ответ

Возвращает: `SavePollResponse`

## Пример

[inline-code-attrs-start title = 'Пример putPoll'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Настройте авторизацию по API-ключу: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// раскомментируйте ниже, чтобы задать префикс (например, Bearer) для API-ключа, если необходимо
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPutInput = CommentPollPutInput(); // CommentPollPutInput | 
final replaceVotes = true; // bool | 

try {
    final result = api_instance.putPoll(tenantId, commentId, commentPollPutInput, replaceVotes);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->putPoll: $e\n');
}
[inline-code-end]