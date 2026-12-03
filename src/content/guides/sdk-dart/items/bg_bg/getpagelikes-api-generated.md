Брой харесвания за страница, по избор с потребителите, които са я харесали.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| urlId | string | query | Да |  |
| includeUserInfo | string | query | Не | "public" пропуска потребителите с лични профили, "include-private" ги включва. |

## Отговор

Връща: `GetPageLikesAPIResponse`

## Пример

[inline-code-attrs-start title = 'Пример за getPageLikes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\" пропуска потребителите с лични профили, \"include-private\" ги включва.

try {
    final result = api_instance.getPageLikes(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageLikes: $e\n');
}
[inline-code-end]