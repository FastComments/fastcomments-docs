Enfileira um job em lote que reverte cada migração de um job migrate-pages, do mais recente para o mais antigo. Disponível por 90 dias.
Os registros alterados desde a migração são deixados intactos, então uma edição posterior nunca é sobrescrita.
Consulte GET /api/v1/batch-jobs/{batchJobId} para ver as contagens de restaurados/ignorados.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| undoId | string | path | Sim |  |

## Resposta

Retorna: `QueuePageMigrationJobAPIResponse`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de undoPageMigrations'; type = ''; isFunctional = false; inline-code-attrs-end]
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