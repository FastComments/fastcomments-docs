## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | path | Evet |  |
| urlId | string | query | Evet |  |
| id | string | query | Evet |  |
| title | string | query | Hayır |  |
| sso | string | query | Hayır |  |

## Yanıt

Döndürür: `CreateV1PageReact`

## Örnek

[inline-code-attrs-start title = 'createV2PageReact Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final id = id_example; // String | 
final title = title_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.createV2PageReact(tenantId, urlId, id, CreateV2PageReactOptions(title: title, sso: sso));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->createV2PageReact: $e\n');
}
[inline-code-end]