ישנם מספר endpoints לקבלת הספירות, בהתאם למה שאתם צריכים ואם ברצונכם לקבל אותן מדפדפן, משרת, או באמצעות
ה-SDK של ה-API.

## ספירות תגובות ציבוריות

ניתן לקבל את ספירות התגובות הציבוריות באמצעות ה-widgets לעיל או באמצעות ה-APIs שהם משתמשים בהם. ה-APIs הללו לא השתנו מאז 2019 ו
לעולם לא ישתנו.

[inline-code-attrs-start title = 'Endpoint לספירה בודדת'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

פעולה זו תחזיר מבנה כזה:

[inline-code-attrs-start title = 'תשובת Endpoint לספירה בודדת'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

המאפיין `postfix` תמיד נכלל.

[inline-code-attrs-start title = 'Endpoint לספירה מרובה'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

פעולה זו תחזיר מבנה כזה:

[inline-code-attrs-start title = 'תשובת Endpoint לספירה מרובה'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

האובייקט `counts` מאוכלס רק עבור דפים שיש להם ספירות, ולכן יש להתייחס ל-`urlId` שחסר ב-`counts` כאפס תגובות. כל מפתח ב-`counts` הוא ה-`urlId` בדיוק כפי ששלחתם אותו. המפה `translations` תמיד קיימת מכיוון שהיא משמשת את ה-widget.

ניתן לבקש עד 2,000 `urlIds` בכל קריאה. בקשות עם יותר מחזירות `422` עם הקוד `too-many-ids`. כדי לקבל ספירות עבור דפים נוספים, חלקו אותן על פני מספר קריאות.

ה-endpoint המרובה הוא הדרך הטובה ביותר להציג ספירות עבור רשימת דפים, כגון אינדקס מאמרים או דף קטגוריה. קריאה אחת מכסה את כל הרשימה, מהדפדפן או מהשרת שלכם. אין צורך במפתח API.

### קרדיטים

כל קריאה ל-endpoints הציבוריים לספירה משתמשת בקרדיט Widget קטן אחד, ולא בקרדיטים של API. קריאה מרובה משתמשת בקרדיט אחד ללא קשר למספר ה-`urlIds` שהיא כוללת, ולכן אחזור הספירות עבור רשימה של 50 מאמרים בקריאה מרובה אחת עולה 1 קרדיט במקום 50.

### התנהגות Endpoint ציבורי / מטמון

ל-endpoints הציבוריים יש מנגנון מטמון של 60 שניות לטיפול בעומסי תנועה גבוהים. באופן פנימי זהו מטמון LRU בזיכרון לכל thread בשרת,
ולכן ייתכן שתראו ספירות משתנות מעט (עולות ואז חוזרות למטה באופן זמני) כאשר אנשים משאירים הרבה תגובות.

ה-endpoints הציבוריים תמיד מחזירים את ספירת התגובות *הכוללת*, ולא את ספירת התגובות הראשיות.

### APIs / SDK בצד השרת

הדרך לקבל תגובות מהשרת שלכם היא לקרוא ל-[Pages API](/guide-api.html#page-structure) ולקבל את אובייקט הדף, המכיל את ספירת התגובות הכוללת
ואת ספירת התגובות הראשיות. אנו מספקים SDKs המאפשרים לקרוא ל-API זה ללא בניית הבקשה ידנית, ומספקים ערכי החזרה מוגדרי טיפוסים.

`GET /api/v1/pages/by-url-id` מחזיר דף בודד. `GET /api/v1/pages` מחזיר את כל הדפים בחשבונכם בתשובה אחת, ללא עימוד, ולכן באתר עם
דפים רבים הוא מיועד לסנכרון מלא תקופתי, ולא להצגת ספירות. כדי להציג ספירות עבור דפים רבים בבת אחת, השתמשו ב-endpoint המרובה לעיל.