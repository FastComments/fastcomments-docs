Хто проголосував за який варіант. Анонімні опитування ніколи не дають відповіді, опитування лише для адміністраторів дають відповідь лише для адміністратора або модератора.

## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | path | Так |  |
| commentId | string | path | Так |  |
| urlId | string | query | Ні |  |
| page | integer | query | Ні |  |
| search | string | query | Ні |  |
| sso | string | query | Ні |  |

## Відповідь

Повертає: `GetPollVoterNamesSuccessResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад getPollVoters'; type = ''; isFunctional = false; inline-code-attrs-end]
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