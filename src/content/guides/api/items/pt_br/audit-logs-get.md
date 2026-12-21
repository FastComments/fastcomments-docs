[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API usa paginação, fornecida pelos parâmetros `skip`, `limit`, `before` e `after`. Os AuditLogs são retornados em páginas de `1000` por padrão, com um `limit` máximo de `10000`, ordenados por `when` e `id`. As páginas são grandes porque este endpoint geralmente é usado para exportar o histórico em vez de navegar por ele interativamente.

Cada `100` logs retornados tem um custo de crédito de `1`.

Por padrão, você receberá uma lista com **os itens mais recentes primeiro**. Dessa forma, você pode fazer polling começando com `skip=0`, paginando até encontrar o último registro que consumiu.

Alternativamente, você pode ordenar do mais antigo para o mais recente e paginar até que não haja mais registros.

A ordenação pode ser feita definindo `order` como `ASC` ou `DESC`. O padrão é `DESC`.

Consultas por data são possíveis via `before` e `after` como timestamps em milissegundos. `before` e `after` NÃO são inclusivos, e qualquer um deles pode ser usado isoladamente.

## Descobrindo o que aconteceu com uma pessoa

Cada evento registra quem o executou (`username`, `userId`, `ip`) e, separadamente, sobre o que foi executado. `targetLabel` é um rótulo legível para humanos desse objeto, por exemplo `jsmith (jsmith@example.com)`, e `targetId` é o seu id. Use `target` para uma correspondência de substring sem diferenciação de maiúsculas e minúsculas no rótulo quando você souber o nome ou e-mail de uma pessoa, mas não o seu id.

As exclusões capturam o rótulo no momento do evento, portanto um usuário ou moderador removido ainda pode ser identificado após o registro subjacente ter sido excluído.

## Tenants gerenciados

Se o seu tenant gerencia outros tenants, defina `includeManagedTenants=true` para retornar eventos do seu tenant e de todos os tenants que ele gerencia em uma única resposta. O `tenantId` de cada log retornado indica de qual tenant ele veio.

[inline-code-attrs-start title = 'Exemplo de cURL para AuditLog'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Máximo de 10000. O padrão é 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Apenas eventos executados por este username. **/
    username?: string
    /** Apenas eventos deste endereço IP. **/
    ip?: string
    /** Apenas eventos deste tipo. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Apenas eventos deste recurso, ex.: User ou Moderator. **/
    resourceName?: string
    /** Apenas eventos cujo objeto afetado tem este id. **/
    targetId?: string
    /** Correspondência de substring sem diferenciação de maiúsculas e minúsculas no rótulo do objeto afetado. **/
    target?: string
    /** Também retornar eventos dos tenants gerenciados por este tenant. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Incluído em caso de falha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Incluído em caso de falha. **/
    reason?: string
    /** Os logs! **/
    auditLogs: AuditLog[]
}
[inline-code-end]