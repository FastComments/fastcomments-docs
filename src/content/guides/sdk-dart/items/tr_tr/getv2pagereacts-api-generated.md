## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | path | Evet |  |
| urlId | string | query | Evet |  |
| sso | string | query | Hayır |  |
| includeUserInfo | string | query | Hayır | Ayarlandığında, her react kimliği için kullanıcıları döndürür (avatarlar ve kullanıcı adları). Yalnızca "public" kabul edilir; bu, özel profilleri hariç tutar. |

## Yanıt

Döndürür: `GetV2PageReacts`

## Örnek

[inline-code-attrs-start title = 'getV2PageReacts Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Ayarlandığında, her react kimliği için kullanıcıları döndürür (avatarlar ve kullanıcı adları). Yalnızca \"public\" kabul edilir; bu, özel profilleri hariç tutar.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]