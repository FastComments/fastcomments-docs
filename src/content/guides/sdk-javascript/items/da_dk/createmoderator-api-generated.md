## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createModeratorBody | CreateModeratorBody | Ja |  |

## Svar

Returnerer: [`CreateModeratorResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateModeratorResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'createModerator Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'headless_5f2a9c8e1b3d4a7f9e0c';

const createModeratorBody: CreateModeratorBody = {
  email: 'sarah.chen@fastcomments.com',
  name: 'Sarah Chen',
  permissions: ['moderate-comments', 'ban-users'],
  notifyOnNewComments: true
};

const response: CreateModeratorResponse = await createModerator(tenantId, createModeratorBody);

const status: APIStatus = response.status;
const moderator: APIModerator | undefined = response.moderator;
console.log(`Created moderator with status: ${status}`);
[inline-code-end]