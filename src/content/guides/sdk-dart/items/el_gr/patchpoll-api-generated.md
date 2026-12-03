Επεξεργασία δημοσκόπησης επί τόπου, διατηρώντας τους μετρητές της: αλλάξτε την ερώτηση, μετονομάστε μια επιλογή, κλείστε ή ανοίξτε ξανά τη δημοσκόπηση,
ή αλλάξτε ποιοι μπορούν να δουν τους ψηφίσαντες. Οι επιλογές προσδιορίζονται με id - για να τις προσθέσετε, αφαιρέσετε ή αναδιατάξετε, στείλτε PUT με την πλήρη λίστα.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| commentId | string | path | Ναι |  |

## Απάντηση

Επιστρέφει: `SavePollResponse`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα patchPoll'; type = ''; isFunctional = false; inline-code-attrs-end]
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