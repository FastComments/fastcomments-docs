Uredite anketo na mestu, pri čemer ohranite njenih števec: spremenite vprašanje, preimenujte možnost, jo zaprite ali ponovno odprite,
ali spremenite, kdo lahko vidi volivce. Možnosti so naslovljene z id - za dodajanje, odstranjevanje ali preurejanje jih PUT s celotnim seznamom.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |

## Odgovor

Vrne: `SavePollResponse`

## Primer

[inline-code-attrs-start title = 'Primer patchPoll'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPatch = CommentPollPatch(); // CommentPollPatch | 

try {
    final result = api_instance.patchPoll(tenantId, commentId, commentPollPatch);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->patchPoll: $e\n');
}
[inline-code-end]