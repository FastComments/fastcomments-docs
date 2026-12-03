## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | path | Evet |  |
| urlId | string | query | Evet |  |
| sso | string | query | Hayır |  |
| includeUserInfo | string | query | Hayır | Ayarlandığında, sayfayı beğenen kullanıcıları döndürür (avatarlar ve kullanıcı adları). Yalnızca "public" kabul edilir; bu, özel profilleri çıkarır. |

## Yanıt

Döndürür: `GetV1PageLikes`

## Örnek

[inline-code-attrs-start title = 'getV1PageLikes Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Ayarlandığında, sayfayı beğenen kullanıcıları döndürür (avatarlar ve kullanıcı adları). Yalnızca \"public\" kabul edilir; bu, özel profilleri çıkarır.

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]