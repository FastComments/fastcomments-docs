Wie op welke optie heeft gestemd. Anonieme polls geven nooit antwoord, polls die alleen voor admins zijn geven alleen antwoord voor een admin of moderator.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| commentId | string | path | Ja |  |
| urlId | string | query | Nee |  |
| page | integer | query | Nee |  |
| search | string | query | Nee |  |
| sso | string | query | Nee |  |

## Response

Geeft terug: `GetPollVoterNamesSuccessResponse`

## Voorbeeld

[inline-code-attrs-start title = 'getPollVoters Voorbeeld'; type = ''; isFunctional = false; inline-code-attrs-end]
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