Neocities שולחת כותרת `Content-Security-Policy` עם כל דף. הכותרת מגבילה אילו משאבים חיצוניים דף יכול לטעון וליצור איתם קשר.

עד ל-31 באוקטובר 2026, המדיניות עבור חשבונות חינמיים חסמה סקריפטים מפני בקשת נתונים מאתרים אחרים וחסמה טפסים מפני שליחה לאתרים אחרים. וידג'טים של תגובות שהסתמכו על אחת מאלה לא עבדו בחשבונות חינמיים.

מתאריך זה, חשבונות חינמיים משתמשים במדיניות מקלה:

[inline-code-attrs-start title = 'מדיניות Content-Security-Policy של Neocities לחשבונות חינמיים'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

הקוד של FastComments טוען סקריפט אחד מ-`cdn.fastcomments.com` ומציג את אזור התגובות ב-iframe המוגש מ-`fastcomments.com`. המדיניות מאפשרת את שניהם. אין צורך בתוכנית Supporter ואין צורך בשינוי באתר.

אם אזור התגובות לא מופיע, פתחו את קונסולת המפתחים של הדפדפן בדף ובדקו הודעות שמזכירות `Content-Security-Policy`.