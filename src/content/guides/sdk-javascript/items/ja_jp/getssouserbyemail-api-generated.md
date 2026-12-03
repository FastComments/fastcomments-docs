## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| email | string | はい |  |

## レスポンス

戻り値: [`GetSSOUserByEmailAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUserByEmailAPIResponse.ts)

## 例

[inline-code-attrs-start title = 'getSSOUserByEmail の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '58af2a6f0c5e42123becf7c6';

const email: string = 'jane.doe@acmecorp.com';

const response: GetSSOUserByEmailAPIResponse = await getSSOUserByEmail(tenantId, email);

const user: APISSOUser = response.user;

const userEmail: string = user.email;

const userName: string = user.name;
[inline-code-end]