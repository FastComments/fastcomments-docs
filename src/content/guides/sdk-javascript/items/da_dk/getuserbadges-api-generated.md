## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| userId | string | Nej |  |
| badgeId | string | Nej |  |
| type | number | Nej |  |
| displayedOnComments | boolean | Nej |  |
| limit | number | Nej |  |
| skip | number | Nej |  |

## Svar

Returnerer: [`APIGetUserBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgesResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'getUserBadges Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a  1a9a8a7a6a5a4a3a2a1a0a9a8a7a6a';

// Hent alle badges for en bruger
const response: APIGetUserBadgesResponse = await getUserBadges(tenantId, '65f2a8b7c9d1e4a3b2c1d0e9');

const status: APIStatus = response.status;
const badges: APIUserBadge[] = response.badges ?? [];
console.log(status.success, badges.length);

// Hent et specifikt badge med filtrering og paginering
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