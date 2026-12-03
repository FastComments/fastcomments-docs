Pone en cola un trabajo por lotes que revierte cada migración de un trabajo migrate-pages, del más reciente al más antiguo. Disponible durante 90 días.
Los registros modificados desde la migración se dejan intactos, por lo que una edición posterior nunca se sobrescribe.
Consulte GET /api/v1/batch-jobs/{batchJobId} para obtener los recuentos de restaurados/omitidos.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |
| undoId | string | path | Sí |  |

## Respuesta

Devuelve: `QueuePageMigrationJobAPIResponse`

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de undoPageMigrations'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final undoId = undoId_example; // String | 

try {
    final result = api_instance.undoPageMigrations(tenantId, undoId);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->undoPageMigrations: $e\n');
}
[inline-code-end]