## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| urlId | string | query | Да |  |
| sso | string | query | Не |  |
| includeUserInfo | string | query | Не | Когато е зададено, връща потребителите, харесали страницата (аватари и потребителски имена). Приема се само "public", което пропуска частните профили. |

## Отговор

Връща: `GetV1PageLikes`

## Пример

[inline-code-attrs-start title = 'Пример за getV1PageLikes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Когато е зададено, връща потребителите, харесали страницата (аватари и потребителски имена). Приема се само \"public\", което пропуска частните профили.

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]