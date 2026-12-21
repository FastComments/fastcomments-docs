[api-resource-header-start name = 'TenantDailyUsage'; route = 'GET /api/v1/tenant-daily-usage'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta rota permite buscar o uso de um tenant por ano, mês e dia. Até 365 objetos podem ser retornados, e o custo é de 1 crédito de API por 10 objetos.

Os objetos de resposta são ordenados pela data de criação (os mais antigos primeiro).

[inline-code-attrs-start title = 'Exemplo de busca cURL de TenantDailyUsage'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-daily-usage?tenantId=demo&API_KEY=DEMO_API_SECRET&yearNumber=2022&monthNumber=2&dayNumber=10'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da requisição TenantDailyUsage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageQueryParams {
    tenantId: string
    API_KEY: string
    /** Baseado em UTC. **/
    yearNumber?: number
    /** Baseado em zero. Baseado em UTC. **/
    monthNumber?: number
    /** Baseado em um. Baseado em UTC. **/
    dayNumber?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da resposta TenantDailyUsage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantDailyUsageResponse {
    status: 'success' | 'failed'
    /** Incluído em caso de falha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found'
    /** Incluído em caso de falha. **/
    reason?: string
    tenantDailyUsages: TenantDailyUsage[]
}
[inline-code-end]