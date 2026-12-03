## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| skip | number | 아니요 |  |

## 응답

반환값: [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantUsersResponse.ts)

## 예제

[inline-code-attrs-start title = 'getTenantUsers 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

// 필수 매개변수만으로 호출
const response: GetTenantUsersResponse = await getTenantUsers(tenantId);

// 선택적 skip 매개변수와 함께 호출
const paginatedResponse: GetTenantUsersResponse = await getTenantUsers(tenantId, 10);

console.log(`Fetched ${paginatedResponse.users?.length ?? 0} tenant users`);
[inline-code-end]