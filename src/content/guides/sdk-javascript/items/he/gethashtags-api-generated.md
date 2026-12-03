## פרמטרים

| שם | סוג | חובה | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| page | number | לא |  |

## תשובה

מחזיר: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## דוגמה

[inline-code-attrs-start title = 'דוגמת getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// קריאה ללא פרמטר ה-page האופציונלי
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// קריאה עם פרמטר ה-page האופציונלי
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// גישה לנתוני התשובה עם הטיפוסים המתאימים
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]