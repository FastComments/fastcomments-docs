## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| createEmailTemplateBody | CreateEmailTemplateBody | Ναι |  |

## Απάντηση

Επιστρέφει: [`CreateEmailTemplateResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateEmailTemplateResponse.ts)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα createEmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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