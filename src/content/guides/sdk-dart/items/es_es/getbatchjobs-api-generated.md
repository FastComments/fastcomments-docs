Los trabajos por lotes del tenant (importaciones, exportaciones, migraciones de páginas...), del más reciente al más antiguo.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |
| type | string | query | No | Solo los trabajos de este tipo, por ejemplo migrate-pages. |
| status | string | query | No | Solo los trabajos con este estado: requested, running, success o failed. |
| skip | integer | query | No | Cuántos trabajos omitir, para paginación. |

## Respuesta

Devuelve: `GetBatchJobsAPIResponse`

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Solo los trabajos de este tipo, por ejemplo migrate-pages.
final status = status_example; // String | Solo los trabajos con este estado: requested, running, success o failed.
final skip = 56; // int | Cuántos trabajos omitir, para paginación.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]