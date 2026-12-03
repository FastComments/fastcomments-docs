## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| title | string | query | Nee |  |
| sso | string | query | Nee |  |

## Response

Retourneert: `CreateV1PageReact`

## Voorbeeld

[inline-code-attrs-start title = 'createV1PageReact Voorbeeld'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final title = title_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.createV1PageReact(tenantId, urlId, CreateV1PageReactOptions(title: title, sso: sso));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->createV1PageReact: $e\n');
}
[inline-code-end]