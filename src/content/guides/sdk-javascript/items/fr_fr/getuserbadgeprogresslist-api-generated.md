## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| userId | string | Non |  |
| limit | number | Non |  |
| skip | number | Non |  |

## Réponse

Retourne : [`APIGetUserBadgeProgressListResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressListResponse.ts)

## Exemple

[inline-code-attrs-start title = 'Exemple de getUserBadgeProgressList'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const response: APIGetUserBadgeProgressListResponse = await getUserBadgeProgressList(
  tenantId,
  {
    limit: 25,
    skip: 0
  }
);

const status: APIStatus = response.status;
const badgeProgress: APIUserBadgeProgress[] = response.badgeProgress ?? [];

console.log(`Fetched ${badgeProgress.length} badge progress entries with status: ${status.success}`);
[inline-code-end]