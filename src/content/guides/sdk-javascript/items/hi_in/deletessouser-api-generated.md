## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| id | string | हाँ |  |
| deleteComments | boolean | नहीं |  |
| commentDeleteMode | string | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'deleteSSOUser उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// उनकी टिप्पणियाँ हटाए बिना एक SSO उपयोगकर्ता को हटाएँ
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// उनकी टिप्पणियों सहित एक SSO उपयोगकर्ता को हटाएँ
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]