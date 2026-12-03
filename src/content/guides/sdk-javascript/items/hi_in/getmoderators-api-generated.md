## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| skip | number | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`GetModeratorsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetModeratorsResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'getModerators उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async function demonstrateGetModerators(): Promise<void> {
  const tenantId: string = "5a7fa6a2f2d3b41d88fed72c";

  // मूल उपयोग
  const response: GetModeratorsResponse = await getModerators(tenantId);

  console.log(`Status: ${response.status}`);
  response.moderators.forEach((moderator: APIModerator) => {
    console.log(`Moderator: ${moderator.name} (${moderator.email})`);
  });

  // वैकल्पिक skip पैरामीटर के साथ (पेजिनेशन)
  const paginatedResponse: GetModeratorsResponse = await getModerators(tenantId, 50);
  console.log(`Fetched ${paginatedResponse.moderators.length} moderators with skip=50`);
}
[inline-code-end]