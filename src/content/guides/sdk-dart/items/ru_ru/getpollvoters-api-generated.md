Кто проголосовал за какой вариант. Анонимные опросы никогда не возвращают ответ, опросы только для администраторов возвращают ответ только для администратора или модератора.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| commentId | string | path | Да |  |
| urlId | string | query | Нет |  |
| page | integer | query | Нет |  |
| search | string | query | Нет |  |
| sso | string | query | Нет |  |

## Ответ

Возвращает: `GetPollVoterNamesSuccessResponse`

## Пример

[inline-code-attrs-start title = 'Пример getPollVoters'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final urlId = urlId_example; // String | 
final page = 56; // int | 
final search = search_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.getPollVoters(tenantId, commentId, GetPollVotersOptions(urlId: urlId, page: page, search: search, sso: sso));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getPollVoters: $e\n');
}
[inline-code-end]