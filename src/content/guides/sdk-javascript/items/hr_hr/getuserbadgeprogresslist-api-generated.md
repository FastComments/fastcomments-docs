## Parametri

| Naziv | Vrsta | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| userId | string | Ne |  |
| limit | number | Ne |  |
| skip | number | Ne |  |

## Odgovor

Vraća: [`APIGetUserBadgeProgressListResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressListResponse.ts)

## Primjer

[inline-code-attrs-start title = 'Primjer za getUserBadgeProgressList'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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