Hvem stemte på hvilken mulighed. Anonyme afstemninger svarer aldrig, kun-admin-afstemninger svarer kun for en admin eller moderator.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| commentId | string | path | Ja |  |
| urlId | string | query | Nej |  |
| page | integer | query | Nej |  |
| search | string | query | Nej |  |
| sso | string | query | Nej |  |

## Svar

Returnerer: `GetPollVoterNamesSuccessResponse`

## Eksempel

[inline-code-attrs-start title = 'getPollVoters Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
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