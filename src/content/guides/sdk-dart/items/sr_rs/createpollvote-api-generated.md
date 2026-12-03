Гласајте на анкети или преместите постојећи глас на другу опцију. Гласач може имати највише један глас по
анкети, тако да поновни позив за истог гласача премешта његов глас уместо да додаје нови.

Ово поштује подешавања анкете сајта: ако је гласање ограничено само на пријављене кориснике, глас са само
anonUserId се одбија, а анонимни гласови су ограничени по IP адреси по анкети.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Одговор

Враћа: `CreatePollVoteResponse`

## Пример

[inline-code-attrs-start title = 'createPollVote пример'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Конфигуришите API кључ ауторизацију: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// одкоментаришите испод да бисте подесили префикс (нпр. Bearer) за API кључ, ако је потребно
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