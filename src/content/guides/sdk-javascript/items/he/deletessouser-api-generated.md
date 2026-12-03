## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| id | string | כן |  |
| deleteComments | boolean | לא |  |
| commentDeleteMode | string | לא |  |

## תגובה

מחזיר: [`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-deleteSSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// מחיקת משתמש SSO ללא מחיקת התגובות שלו
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// מחיקת משתמש SSO יחד עם התגובות שלו
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]