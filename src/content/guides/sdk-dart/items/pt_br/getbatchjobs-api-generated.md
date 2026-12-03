Os trabalhos em lote do tenant (importações, exportações, migrações de páginas...), do mais recente para o mais antigo.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| type | string | query | Não | Apenas trabalhos deste tipo, por exemplo migrate-pages. |
| status | string | query | Não | Apenas trabalhos neste status: requested, running, success ou failed. |
| skip | integer | query | Não | Quantos trabalhos pular, para paginação. |

## Resposta

Retorna: `GetBatchJobsAPIResponse`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Apenas trabalhos deste tipo, por exemplo migrate-pages.
final status = status_example; // String | Apenas trabalhos neste status: requested, running, success ou failed.
final skip = 56; // int | Quantos trabalhos pular, para paginação.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]