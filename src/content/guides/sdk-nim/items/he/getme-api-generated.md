מזהה את פרטי ההתחברות בשימוש: הטננט שאליו הם שייכים ו, עבור אסימוני OAuth, המשתמש שאישר אותם.
אינטגרציות משתמשות בכך כדי לבדוק חיבור ולתייג אותו.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |

## תגובה

מחזיר: [`Option[GetMeResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_me_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמת getMe'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getMe(
  tenantId = "my-tenant-123"
)

if response.isSome:
  let me = response.get()
  echo "Current user: ", me
else:
  echo "Failed to fetch user info: ", httpResponse.status
[inline-code-end]