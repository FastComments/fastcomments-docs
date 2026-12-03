מזהה את פרטי ההתחברות בשימוש: הטננט אליו הם שייכים ו, עבור אסימוני OAuth, המשתמש שאישר אותם.
אינטגרציות משתמשות בזה כדי לבדוק חיבור ולתייג אותו.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |

## תגובה

מחזיר: [`GetMeResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetMeResponse.h)

## דוגמה

[inline-code-attrs-start title = 'דוגמת getMe'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
api->getMe(utility::string_t(U("my-tenant-123")))
    .then([](std::shared_ptr<GetMeResponse> response) {
        if (response) {
            ucout << U("Current user retrieved successfully.") << std::endl;
        }
    })
    .wait();
[inline-code-end]