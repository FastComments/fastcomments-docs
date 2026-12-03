## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| userId | string | Ne |  |
| badgeId | string | Ne |  |
| type | number | Ne |  |
| displayedOnComments | boolean | Ne |  |
| limit | number | Ne |  |
| skip | number | Ne |  |

## Odgovor

Vrne: [`APIGetUserBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgesResponse.ts)

## Primer

[inline-code-attrs-start title = 'Primer getUserBadges'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a  1a9a8a7a6a5a4a3a2a1a0a9a8a7a6a';

// Pridobi vse značke za uporabnika
const response: APIGetUserBadgesResponse = await getUserBadges(tenantId, '65f2a8b7c9d1e4a3b2c1d0e9');

const status: APIStatus = response.status;
const badges: APIUserBadge[] = response.badges ?? [];
console.log(status.success, badges.length);

// Pridobi določeno značko s filtriranjem in paginacijo
const filtered: APIGetUserBadgesResponse = await getUserBadges(
  tenantId,
  '65f2a8b7c9d1e4a3b2c1d0e9',
  'top-commenter',
  1,
  true,
  10,
  0
);
[inline-code-end]