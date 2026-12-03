## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| skip | number | 아니요 |  |

## 응답

반환값: [`GetModeratorsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetModeratorsResponse.ts)

## 예제

[inline-code-attrs-start title = 'getModerators 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async function demonstrateGetModerators(): Promise<void> {
  const tenantId: string = "5a7fa6a2f2d3b41d88fed72c";

  // 기본 사용법
  const response: GetModeratorsResponse = await getModerators(tenantId);

  console.log(`Status: ${response.status}`);
  response.moderators.forEach((moderator: APIModerator) => {
    console.log(`Moderator: ${moderator.name} (${moderator.email})`);
  });

  // 선택적 skip 매개변수 사용 (페이지네이션)
  const paginatedResponse: GetModeratorsResponse = await getModerators(tenantId, 50);
  console.log(`Fetched ${paginatedResponse.moderators.length} moderators with skip=50`);
}
[inline-code-end]