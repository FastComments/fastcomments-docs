Ποιος ψήφισε για ποια επιλογή. Τα ανώνυμα ψηφοφορίες δεν απαντούν ποτέ, οι ψηφοφορίες μόνο για διαχειριστές απαντούν μόνο για διαχειριστή ή συντονιστή.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ναι |  |
| commentId | string | path | Ναι |  |
| urlId | string | query | Όχι |  |
| page | integer | query | Όχι |  |
| search | string | query | Όχι |  |
| sso | string | query | Όχι |  |

## Απάντηση

Επιστρέφει: `GetPollVoterNamesSuccessResponse`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getPollVoters'; type = ''; isFunctional = false; inline-code-attrs-end]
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