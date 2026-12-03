## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createUserBadgeParams | CreateUserBadgeParams | Ja |  |

## Antwort

Gibt zurück: [`APICreateUserBadgeResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APICreateUserBadgeResponse.ts)

## Beispiel

[inline-code-attrs-start title = 'createUserBadge Beispiel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const createUserBadgeParams: CreateUserBadgeParams = {
  userId: 'user_789xyz',
  badgeId: 'top_commenter_2024',
  awardedAt: '2024-06-15T14:30:00Z',
  notificationMessage: 'You earned the Top Commenter badge for 2024!'
};

const response: APICreateUserBadgeResponse = await createUserBadge(tenantId, createUserBadgeParams);

const badge: APIUserBadge = response.userBadge;
const requestSucceeded: boolean = response.status === 'success';

if (requestSucceeded) {
  console.log(`Badge created: ${badge.badgeId} for user ${badge.userId}`);
}
[inline-code-end]