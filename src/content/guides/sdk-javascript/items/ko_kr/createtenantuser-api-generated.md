## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| createTenantUserBody | CreateTenantUserBody | 예 |  |

## 응답

반환값: [`CreateTenantUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateTenantUserResponse.ts)

## 예제

[inline-code-attrs-start title = 'createTenantUser 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = "5a2fe910c45f3a4b8c9d0e1f";

const createTenantUserBody: CreateTenantUserBody = {
  email: "jane.smith@acmecorp.com",
  name: "Jane Smith",
  password: "S3cureP@ssw0rd!",
  role: "admin",
  ssoId: "sso-jane-8837",
  avatar: "https://cdn.acmecorp.com/avatars/jane.png",
  notifyOnModeration: true,
  digestEmailFrequency: DigestEmailFrequency.DAILY,
  verified: true
};

const response: CreateTenantUserResponse = await createTenantUser(tenantId, createTenantUserBody);

if (response.status === APIStatus.SUCCESS) {
  const createdUser: APITenantUser = response.tenantUser;
  console.log(`Created user ${createdUser.name} (${createdUser.email})`);
}
[inline-code-end]