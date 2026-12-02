#### דומיינים של Kinsta

FastComments נטען רק בדומיינים הרשומים ב[דף הגדרת הדומיינים](https://fastcomments.com/auth/my-account/configure-domains) של החשבון שלך. הוסף כל דומיין שממנו האתר מוגש:

- הדומיין המותאם אישית של האתר, למשל `example.com`.
- הדומיין הזמני, `sitename.kinsta.cloud`, אם מבקרים או בודקים משתמשים בו. הוא מופיע ב-MyKinsta בדף ה-`Domains` של האתר.
- דומיינים של סביבות Staging, אם אתה בודק את FastComments ב-Staging. סביבות Staging רגילות משתמשות ב-`stg-sitename-environmentname.kinsta.cloud` וסביבות Staging פרימיום משתמשות ב-`env-sitename-environmentname.kinsta.cloud`. סביבות Staging ישנות עשויות להשתמש ב-`staging-sitename.kinsta.cloud`.

#### סביבות Staging

סביבת Staging של Kinsta היא עותק של האתר החי. מטמון העמודים המלא של Kinsta מושבת ב-Staging כברירת מחדל, ומשימות ה-cron של השרת בסביבה החיה אינן פעילות ב-Staging ([תיעוד Kinsta: סביבות Staging](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

כאשר סביבת Staging נוצרת מאתר חי שכבר מריץ את FastComments, מסד הנתונים שהועתק כולל את הגדרות התוסף ואת הטוקן המחבר אותו לחשבון ה-FastComments שלך.

התוסף מזהה את שרשור התגובות של פוסט לפי מזהה הפוסט שלו, ולא לפי דומיין. פוסט בעותק ה-Staging של האתר מציג את אותו שרשור תגובות כמו הפוסט באתר החי, ותגובות שפורסמו ב-Staging מופיעות באתר החי. מחק תגובות בדיקה בלוח הניהול של FastComments.

הטוקן שהועתק מאפשר לאתר ה-Staging להריץ סנכרון תגובות משלו עם אותו חשבון. השבת את התוסף ב-Staging כאשר הוא אינו נבדק. השבתתו מסירה את הטוקן ממסד הנתונים של ה-Staging ומפסיקה את הסנכרון שם. היא אינה משנה את האתר החי.

#### העברת Staging לאתר החי

Kinsta יכולה להעביר קבצים, מסד נתונים, או את שניהם מ-Staging לאתר החי. העברת מסד הנתונים מחליפה את מסד הנתונים החי, ותגובות ושינויים אחרים שבוצעו באתר החי מאז יצירת סביבת ה-Staging יאבדו.

כדי להעביר את תוסף FastComments מ-Staging לאתר החי, העבר רק `Files`, ואז הפעל את התוסף והרץ את הגדרת FastComments באתר החי. הרצת ההגדרה באתר החי מעלה את התגובות הנוכחיות של האתר החי.