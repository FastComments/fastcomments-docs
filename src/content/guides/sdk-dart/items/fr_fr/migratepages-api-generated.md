Met en file d'attente un traitement par lots qui déplace les commentaires, les pages et les enregistrements associés d'un urlId ou d'un domaine vers un autre.
Les migrations par "urlId" ne correspondent qu'au urlId exact. Les migrations par "domaine" recherchent/remplacent la valeur dans chaque urlId et url.
Interrogez GET /api/v1/batch-jobs/{batchJobId} : une fois terminé, il contient les résultats de chaque migration et un undoId.

## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui |  |

## Réponse

Renvoie : `QueuePageMigrationJobAPIResponse`

## Exemple

[inline-code-attrs-start title = 'Exemple migratePages'; type = ''; isFunctional = false; inline-code-attrs-end]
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