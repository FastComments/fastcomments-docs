Προσθέτει στην ουρά μια εργασία δέσμης που μεταφέρει σχόλια, σελίδες και σχετικές εγγραφές από ένα urlId ή domain σε άλλο.
Οι μεταφορές "urlId" ταιριάζουν μόνο το ακριβές urlId. Οι μεταφορές "domain" κάνουν αναζήτηση/αντικατάσταση της τιμής μέσα σε κάθε urlId και url.
Κάντε polling στο GET /api/v1/batch-jobs/{batchJobId}: όταν ολοκληρωθεί, περιλαμβάνει αποτελέσματα ανά μεταφορά και ένα undoId.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |

## Απάντηση

Επιστρέφει: `QueuePageMigrationJobAPIResponse`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα migratePages'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final migrateAPIPagesData = MigrateAPIPagesData(); // MigrateAPIPagesData | 

try {
    final result = api_instance.migratePages(tenantId, migrateAPIPagesData);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->migratePages: $e\n');
}
[inline-code-end]