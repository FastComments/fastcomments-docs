Accoda un job batch che sposta commenti, pagine e record correlati da un urlId o dominio a un altro.
Le migrazioni "urlId" corrispondono solo all'urlId esatto. Le migrazioni "domain" eseguono find/replace del valore all'interno di ogni urlId e url.
Interroga GET /api/v1/batch-jobs/{batchJobId}: una volta completato, contiene i risultati per ogni migrazione e un undoId.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |

## Risposta

Restituisce: `QueuePageMigrationJobAPIResponse`

## Esempio

[inline-code-attrs-start title = 'Esempio di migratePages'; type = ''; isFunctional = false; inline-code-attrs-end]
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