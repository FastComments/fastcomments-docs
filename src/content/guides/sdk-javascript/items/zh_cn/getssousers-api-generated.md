## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| skip | number | 否 |  |

## 响应

返回：[`GetSSOUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUsersResponse.ts)

## 示例

[inline-code-attrs-start title = 'getSSOUsers 示例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '55a76a5ab6571c2b567bc4f7';

const response: GetSSOUsersResponse = await getSSOUsers(tenantId);

const paginatedResponse: GetSSOUsersResponse = await getSSOUsers(tenantId, 20);

const firstUser: APISSOUser | undefined = paginatedResponse.users?.[0];

if (firstUser) {
    console.log(firstUser.email);
}
[inline-code-end]