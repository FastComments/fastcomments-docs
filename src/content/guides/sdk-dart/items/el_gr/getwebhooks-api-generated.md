Εμφανίζει τα webhooks που έχουν ρυθμιστεί για τον tenant, τόσο τις εγγραφές που διαχειρίζεται το dashboard όσο και τις συνδρομές μέσω API.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| event | string | query | Όχι |  |
| domain | string | query | Όχι |  |
| source | string | query | Όχι |  |
| skip | number | query | Όχι |  |

## Απάντηση

Επιστρέφει: `GetWebhooksResponse`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getWebhooks'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final event = ; // WebhookEventName | 
final domain = domain_example; // String | 
final source_ = ; // WebhookSource | 
final skip = 1.2; // double | 

try {
    final result = api_instance.getWebhooks(tenantId, GetWebhooksOptions(event: event, domain: domain, source_: source_, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getWebhooks: $e\n');
}
[inline-code-end]