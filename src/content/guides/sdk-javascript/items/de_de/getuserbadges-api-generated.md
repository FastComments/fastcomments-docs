## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| userId | string | Nein |  |
| badgeId | string | Nein |  |
| type | number | Nein |  |
| displayedOnComments | boolean | Nein |  |
| limit | number | Nein |  |
| skip | number | Nein |  |

## Antwort

Gibt zurück: [`APIGetUserBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgesResponse.ts)

## Beispiel

[inline-code-attrs-start title = 'getUserBadges Beispiel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a  1a9a8a7a6a5a4a3a2a1a0a9a8a7a6a';

// Alle Abzeichen für einen Benutzer abrufen
const response: APIGetUserBadgesResponse = await getUserBadges(tenantId, '65f2a8b7c9d1e4a3b2c1d0e9');

const status: APIStatus = response.status;
const badges: APIUserBadge[] = response.badges ?? [];
console.log(status.success, badges.length);

// Ein bestimmtes Abzeichen mit Filterung und Paginierung abrufen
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