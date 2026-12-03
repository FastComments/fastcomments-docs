## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | path | Так |  |
| urlId | string | query | Так |  |
| sso | string | query | Ні |  |
| includeUserInfo | string | query | Ні | Якщо встановлено, повертає користувачів, які вподобали сторінку (аватари та імена користувачів). Приймається лише "public", що виключає приватні профілі. |

## Відповідь

Повертає: `GetV1PageLikes`

## Приклад

[inline-code-attrs-start title = 'Приклад getV1PageLikes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Якщо встановлено, повертає користувачів, які вподобали сторінку (аватари та імена користувачів). Приймається лише \"public\", що виключає приватні профілі.

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]