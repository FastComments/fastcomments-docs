## פרמטרים

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| sso | string | No |  |

## תגובה

מחזיר: [`GetTenantManualBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantManualBadgesResponse.ts)

## דוגמה

[inline-code-attrs-start title = 'דוגמת getManualBadges'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2f3c8e9b1d440001f2e3a4';

// עם פרמטר SSO אופציונלי
const sso: string = 'a1b2c3d4-e5f6-7890-abcd-ef1234567890';
const badgesWithSso: GetTenantManualBadgesResponse = await getManualBadges(tenantId, sso);

// ללא פרמטר SSO
const badges: GetTenantManualBadgesResponse = await getManualBadges(tenantId);

if (badges.status === 'success') {
  const badge: ModerationTenantBadge | undefined = badges.badges?.[0];
  const firstBadgeName: string | undefined = badge?.name;
}
[inline-code-end]