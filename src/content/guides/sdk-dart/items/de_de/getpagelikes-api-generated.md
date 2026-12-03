Like-Anzahl für eine Seite, optional mit den Benutzern, die sie geliked haben.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| urlId | string | query | Ja |  |
| includeUserInfo | string | query | Nein | „public" lässt Benutzer mit privaten Profilen weg, „include-private" schließt sie ein. |

## Antwort

Gibt zurück: `GetPageLikesAPIResponse`

## Beispiel

[inline-code-attrs-start title = 'getPageLikes Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\" lässt Benutzer mit privaten Profilen weg, \"include-private\" schließt sie ein.

try {
    final result = api_instance.getPageLikes(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageLikes: $e\n');
}
[inline-code-end]