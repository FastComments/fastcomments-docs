## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createEmailTemplateBody | CreateEmailTemplateBody | 是 |  |

## 响应

返回：[`CreateEmailTemplateResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateEmailTemplateResponse.ts)

## 示例

[inline-code-attrs-start title = 'createEmailTemplate 示例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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