Kdo je glasoval za katero možnost. Anonimne ankete nikoli ne vrnejo odgovora, ankete samo za skrbnike pa odgovorijo le za skrbnika ali moderatorja.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| commentId | string | path | Da |  |
| urlId | string | query | Ne |  |
| page | integer | query | Ne |  |
| search | string | query | Ne |  |
| sso | string | query | Ne |  |

## Odgovor

Vrne: `GetPollVoterNamesSuccessResponse`

## Primer

[inline-code-attrs-start title = 'Primer getPollVoters'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final urlId = urlId_example; // String | 
final page = 56; // int | 
final search = search_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.getPollVoters(tenantId, commentId, GetPollVotersOptions(urlId: urlId, page: page, search: search, sso: sso));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getPollVoters: $e\n');
}
[inline-code-end]