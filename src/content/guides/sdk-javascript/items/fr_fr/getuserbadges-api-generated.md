## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| userId | string | Non |  |
| badgeId | string | Non |  |
| type | number | Non |  |
| displayedOnComments | boolean | Non |  |
| limit | number | Non |  |
| skip | number | Non |  |

## Réponse

Retourne : [`APIGetUserBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgesResponse.ts)

## Exemple

[inline-code-attrs-start title = 'Exemple getUserBadges'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a  1a9a8a7a6a5a4a3a2a1a0a9a8a7a6a';

// Récupérer tous les badges d'un utilisateur
const response: APIGetUserBadgesResponse = await getUserBadges(tenantId, '65f2a8b7c9d1e4a3b2c1d0e9');

const status: APIStatus = response.status;
const badges: APIUserBadge[] = response.badges ?? [];
console.log(status.success, badges.length);

// Récupérer un badge spécifique avec filtrage et pagination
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