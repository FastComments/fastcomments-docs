Brugerdefinerede react-tællinger for en side, eventuelt med de brugere, der har reageret.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| urlId | string | query | Ja |  |
| includeUserInfo | string | query | Nej | "public" udelader brugere med private profiler, "include-private" inkluderer dem. |

## Svar

Returnerer: `GetPageReactsAPIResponse`

## Eksempel

[inline-code-attrs-start title = 'getPageReacts Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfigurer API-nøglegodkendelse: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\" udelader brugere med private profiler, \"include-private\" inkluderer dem.

try {
    final result = api_instance.getPageReacts(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageReacts: $e\n');
}
[inline-code-end]