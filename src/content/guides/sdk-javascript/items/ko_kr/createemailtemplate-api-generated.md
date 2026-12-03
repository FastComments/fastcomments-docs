## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| createEmailTemplateBody | CreateEmailTemplateBody | 예 |  |

## 응답

반환값: [`CreateEmailTemplateResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateEmailTemplateResponse.ts)

## 예제

[inline-code-attrs-start title = 'createEmailTemplate 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2f8c9e1b3d4f6a7b8c9d0e';

const createEmailTemplateBody: CreateEmailTemplateBody = {
  name: 'New Comment Notification',
  template: 'Hi \{{commenterName}}, a new comment was posted on \{{pageTitle}}: \{{commentContents}}',
  subject: 'New comment on \{{pageTitle}}',
  fromName: 'MyBlog Notifications',
  fromEmail: 'notifications@myblog.com',
  isDefaultForNewComments: true
};

const response: CreateEmailTemplateResponse = await createEmailTemplate(tenantId, createEmailTemplateBody);
[inline-code-end]