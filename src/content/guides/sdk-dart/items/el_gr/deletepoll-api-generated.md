Αφαιρεί μια δημοσκόπηση από το σχόλιό της, μαζί με κάθε ψήφο που έχει καταχωρηθεί σε αυτήν. Το ίδιο το σχόλιο μένει ανέπαφο.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| commentId | string | path | Ναι |  |

## Απάντηση

Επιστρέφει: `APIEmptyResponse`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα deletePoll'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 

try {
    final result = api_instance.deletePoll(tenantId, commentId);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->deletePoll: $e\n');
}
[inline-code-end]