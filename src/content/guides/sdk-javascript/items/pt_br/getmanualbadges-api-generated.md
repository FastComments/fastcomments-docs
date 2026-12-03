## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| sso | string | Não |  |

## Resposta

Retorna: [`GetTenantManualBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantManualBadgesResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getManualBadges'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2f3c8e9b1d440001f2e3a4';

// Com o parâmetro opcional SSO
const sso: string = 'a1b2c3d4-e5f6-7890-abcd-ef1234567890';
const badgesWithSso: GetTenantManualBadgesResponse = await getManualBadges(tenantId, sso);

// Sem o parâmetro SSO
const badges: GetTenantManualBadgesResponse = await getManualBadges(tenantId);

if (badges.status === 'success') {
  const badge: ModerationTenantBadge | undefined = badges.badges?.[0];
  const firstBadgeName: string | undefined = badge?.name;
}
[inline-code-end]