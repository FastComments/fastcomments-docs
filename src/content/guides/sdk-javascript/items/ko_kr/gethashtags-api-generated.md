## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| page | number | 아니요 |  |

## 응답

반환값: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## 예제

[inline-code-attrs-start title = 'getHashTags 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// 선택적 page 매개변수 없이 호출
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// 선택적 page 매개변수와 함께 호출
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// 적절한 타입으로 응답 데이터 접근
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]