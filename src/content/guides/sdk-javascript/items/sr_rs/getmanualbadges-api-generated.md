## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| sso | string | Не |  |

## Одговор

Враћа: [`GetTenantManualBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantManualBadgesResponse.ts)

## Пример

[inline-code-attrs-start title = 'getManualBadges пример'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2f3c8e9b1d440001f2e3a4';

// Са опционалним SSO параметром
const sso: string = 'a1b2c3d4-e5f6-7890-abcd-ef1234567890';
const badgesWithSso: GetTenantManualBadgesResponse = await getManualBadges(tenantId, sso);

// Без SSO параметра
const badges: GetTenantManualBadgesResponse = await getManualBadges(tenantId);

if (badges.status === 'success') {
  const badge: ModerationTenantBadge | undefined = badges.badges?.[0];
  const firstBadgeName: string | undefined = badge?.name;
}
[inline-code-end]