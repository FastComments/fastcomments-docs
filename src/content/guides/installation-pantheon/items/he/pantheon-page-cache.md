ה-Global CDN של Pantheon מבצע caching לדפים שלמים. FastComments עובד עם זה ללא כללי cache או החרגות, הן ב-WordPress והן ב-Drupal.

#### מבקרים אנונימיים

התוסף של WordPress והמודול של Drupal מפיקים אלמנט container וסקריפט שנטען מ-`cdn.fastcomments.com` וקורא ל-`FastCommentsUI`. התגובות נטענות בדפדפן של המבקר, ולא מוצבות בתוך ה-HTML. הגדרות הווידג'ט בדף זהות עבור כל מבקר אנונימי של אותו דף, ולכן דפים ב-cache נכונים עבור כל המבקרים האנונימיים, ותגובות חדשות מופיעות ללא צורך בניקוי ה-cache.

המודול של Drupal מוסיף גם את הקשר ה-cache `user` ואת תג ה-cache `config:fastcomments.settings` לפלט שלו, כך ש-render cache של Drupal עצמו משתנה לפי משתמש ומאופס כאשר הגדרות המודול נשמרות.

#### משתמשים מחוברים ו-SSO

כאשר SSO מופעל, ה-HTML של הדף מכיל את ה-payload של SSO עבור המשתמש המחובר. ה-Global CDN אינו מבצע caching לבקשות שנושאות cookie של session. רשימת דפוסי ה-cookies שמנקים את ה-cache של Pantheon כוללת את ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, שתואם ל-cookies של session `SESS` ו-`SSESS` של Drupal.
- `wordpress[A-Za-z0-9_]*`, שתואם ל-cookie `wordpress_logged_in_` של WordPress.

בקשות ממשתמשים מחוברים עוקפות את ה-cache, ולכן payload של SSO לעולם לא נשמר בדף ב-cache ולא מוגש למבקר אחר. רשימת ה-cookies נקבעת על ידי Pantheon עבור כל הפלטפורמה ואינה ניתנת לשינוי לכל אתר.

#### ניקוי ה-Cache

נקו את ה-cache של סביבה לאחר הפעלה, הגדרה או הסרה של FastComments בה:

- ב-Site Dashboard, פתחו את הסביבה ולחצו על `Clear Caches`. פעולה זו מנקה את ה-caches של הסביבה ואת ה-Global CDN.
- עם Terminus:

[inline-code-attrs-start title = 'ניקוי ה-cache של הסביבה החיה'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

בעת העלאה (deploy) ל-Live מהדשבורד, האפשרות `Clear Caches` מנקה את ה-cache כחלק מהתהליך. התאמות אישיות של הווידג'ט שנעשו בדשבורד של FastComments אינן דורשות ניקוי cache, מכיוון שהווידג'ט טוען אותן בדפדפן.