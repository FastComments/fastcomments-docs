Les tâches par lots du tenant (imports, exports, migrations de pages...), les plus récentes d'abord.

## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui |  |
| type | string | query | Non | Uniquement les tâches de ce type, par exemple migrate-pages. |
| status | string | query | Non | Uniquement les tâches ayant ce statut : requested, running, success ou failed. |
| skip | integer | query | Non | Nombre de tâches à ignorer, pour la pagination. |

## Réponse

Retourne : `GetBatchJobsAPIResponse`

## Exemple

[inline-code-attrs-start title = 'Exemple getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Uniquement les tâches de ce type, par exemple migrate-pages.
final status = status_example; // String | Uniquement les tâches ayant ce statut : requested, running, success ou failed.
final skip = 56; // int | Nombre de tâches à ignorer, pour la pagination.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]