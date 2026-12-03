Enfileira um job em lote que move comentários, páginas e registros relacionados de um urlId ou domínio para outro.
Migrações por "urlId" correspondem apenas ao urlId exato. Migrações por "domain" fazem localizar/substituir do valor dentro de cada urlId e url.
Consulte GET /api/v1/batch-jobs/{batchJobId} via polling: quando concluído, ele contém os resultados por migração e um undoId.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |

## Resposta

Retorna: `QueuePageMigrationJobAPIResponse`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de migratePages'; type = ''; isFunctional = false; inline-code-attrs-end]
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