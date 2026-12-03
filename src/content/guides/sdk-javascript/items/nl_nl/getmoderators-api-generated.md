## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| skip | number | Nee |  |

## Response

Retourneert: [`GetModeratorsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetModeratorsResponse.ts)

## Voorbeeld

[inline-code-attrs-start title = 'getModerators Voorbeeld'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async function demonstrateGetModerators(): Promise<void> {
  const tenantId: string = "5a7fa6a2f2d3b41d88fed72c";

  // Basisgebruik
  const response: GetModeratorsResponse = await getModerators(tenantId);

  console.log(`Status: ${response.status}`);
  response.moderators.forEach((moderator: APIModerator) => {
    console.log(`Moderator: ${moderator.name} (${moderator.email})`);
  });

  // Met optionele skip-parameter (paginering)
  const paginatedResponse: GetModeratorsResponse = await getModerators(tenantId, 50);
  console.log(`Fetched ${paginatedResponse.moderators.length} moderators with skip=50`);
}
[inline-code-end]