## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ναι |  |
| urlId | string | query | Ναι |  |
| sso | string | query | Όχι |  |
| includeUserInfo | string | query | Όχι | Όταν οριστεί, επιστρέφει τους χρήστες για κάθε react id (avatars και usernames). Αποδέχεται μόνο το "public", το οποίο παραλείπει τα ιδιωτικά προφίλ. |

## Απάντηση

Επιστρέφει: `GetV2PageReacts`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getV2PageReacts'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Όταν οριστεί, επιστρέφει τους χρήστες για κάθε react id (avatars και usernames). Αποδέχεται μόνο το \"public\", το οποίο παραλείπει τα ιδιωτικά προφίλ.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]