## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|-------|-------------|-----------|
| tenantId | string | query | Sim | O tenant para o qual ler os logs de auditoria. |
| limit | integer | query | Não | Quantos logs retornar. Máximo 10000, padrão 1000. |
| skip | integer | query | Não | Quantos logs pular, para paginação. |
| order | string | query | Não | Direção de ordenação do horário do evento. Padrão DESC (mais recentes primeiro). |
| after | integer | query | Não |  |
| before | integer | query | Não |  |
| username | string | query | Não | Retornar apenas eventos realizados por este nome de usuário. |
| ip | string | query | Não | Retornar apenas eventos deste endereço IP. |
| crudType | string | query | Não | Retornar apenas eventos deste tipo: c, r, u, d ou login. |
| resourceName | string | query | Não | Retornar apenas eventos para este recurso, ex.: User ou Moderator. |
| targetId | string | query | Não | Retornar apenas eventos cujo objeto afetado tenha este id. |
| target | string | query | Não | Correspondência de substring sem diferenciar maiúsculas/minúsculas no rótulo do objeto afetado, ex.: um nome de usuário ou e-mail. |
| includeManagedTenants | boolean | query | Não | Também retornar eventos de tenants gerenciados por este tenant. |

## Resposta

Retorna: `GetAuditLogsResponse`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | O tenant para o qual ler os logs de auditoria.
final limit = 56; // int | Quantos logs retornar. Máximo 10000, padrão 1000.
final skip = 56; // int | Quantos logs pular, para paginação.
final order = ; // SORTDIR | Direção de ordenação do horário do evento. Padrão DESC (mais recentes primeiro).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Retornar apenas eventos realizados por este nome de usuário.
final ip = ip_example; // String | Retornar apenas eventos deste endereço IP.
final crudType = crudType_example; // String | Retornar apenas eventos deste tipo: c, r, u, d ou login.
final resourceName = resourceName_example; // String | Retornar apenas eventos para este recurso, ex.: User ou Moderator.
final targetId = targetId_example; // String | Retornar apenas eventos cujo objeto afetado tenha este id.
final target = target_example; // String | Correspondência de substring sem diferenciar maiúsculas/minúsculas no rótulo do objeto afetado, ex.: um nome de usuário ou e-mail.
final includeManagedTenants = true; // bool | Também retornar eventos de tenants gerenciados por este tenant.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]