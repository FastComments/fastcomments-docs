Prilagođeni brojevi reakcija za stranicu, opciono sa korisnicima koji su reagovali.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| urlId | string | query | Da |  |
| includeUserInfo | string | query | Ne | "public" izostavlja korisnike sa privatnim profilima, "include-private" ih uključuje. |

## Odgovor

Vraća: `GetPageReactsAPIResponse`

## Primer

[inline-code-attrs-start title = 'getPageReacts Primer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\" izostavlja korisnike sa privatnim profilima, \"include-private\" ih uključuje.

try {
    final result = api_instance.getPageReacts(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageReacts: $e\n');
}
[inline-code-end]