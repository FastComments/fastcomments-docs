Μεταφράζει τα δοσμένα σχόλια στην τοπική ρύθμιση του widget. Διαθέσιμο μόνο όταν ο αντίστοιχος κανόνας προσαρμογής του widget έχει το Comment Translation ορισμένο σε Automatic ή Manual.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ναι |  |
| urlId | string | query | Ναι |  |
| sso | string | query | Όχι |  |
| locale | string | query | Όχι |  |

## Απάντηση

Επιστρέφει: `CommentTranslationsResponse`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα translateComments'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final commentTranslationsRequest = CommentTranslationsRequest(); // CommentTranslationsRequest | 
final sso = sso_example; // String | 
final locale = locale_example; // String | 

try {
    final result = api_instance.translateComments(tenantId, urlId, commentTranslationsRequest, TranslateCommentsOptions(sso: sso, locale: locale));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->translateComments: $e\n');
}
[inline-code-end]