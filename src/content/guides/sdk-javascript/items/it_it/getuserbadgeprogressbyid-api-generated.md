## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| id | string | Sì |  |

## Risposta

Restituisce: [`APIGetUserBadgeProgressResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di getUserBadgeProgressById'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a3a5f8a6c1a2b3c4d5e6f7a';

async function run(): Promise<void> {
  const response: APIGetUserBadgeProgressResponse = await getUserBadgeProgressById(tenantId, 'user-9f8e7d6c');

  const status: APIStatus = response.status;
  const progress: APIUserBadgeProgress = response.userBadgeProgress;

  console.log(`Progresso del badge recuperato con stato ${status.code}: ${progress.badgeCount} badge ottenuti`);
}

void run();
[inline-code-end]