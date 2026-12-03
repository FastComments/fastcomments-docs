## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| id | string | Sim |  |

## Resposta

Retorna: [`GetTenantPackageResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantPackageResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getTenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = "507f1f77bcf86cd799439011";
const packageId: string = "pkg_100_monthly_professional";

const response: GetTenantPackageResponse = await getTenantPackage(tenantId, packageId);

const status: APIStatus = response.status;
const tenantPackage: APITenantPackage = response.tenantPackage;

console.log(`Package ${tenantPackage.name} for tenant status: ${status}`);
[inline-code-end]