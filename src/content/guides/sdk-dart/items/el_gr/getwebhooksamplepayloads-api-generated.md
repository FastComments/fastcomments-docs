Πρόσφατα σχόλια σε ακριβώς τη μορφή που χρησιμοποιούν οι παραδόσεις webhook, για τη δημιουργία ενσωματώσεων (για παράδειγμα δείγματα δεδομένων Zapier). Κάθε event παραδίδει το ίδιο αντικείμενο σχολίου, οπότε το `event` χρειάζεται μόνο να είναι έγκυρο.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαραίτητο | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| event | string | query | Όχι |  |
| limit | number | query | Όχι |  |

## Απάντηση

Επιστρέφει: `GetWebhookSamplePayloadsResponse`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getWebhookSamplePayloads'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final event = ; // WebhookEventName | 
final limit = 1.2; // double | 

try {
    final result = api_instance.getWebhookSamplePayloads(tenantId, GetWebhookSamplePayloadsOptions(event: event, limit: limit));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getWebhookSamplePayloads: $e\n');
}
[inline-code-end]