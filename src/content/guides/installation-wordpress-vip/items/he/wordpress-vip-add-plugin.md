ב-WordPress VIP לא ניתן להתקין, לעדכן או למחוק תוספים מממשק הניהול של WordPress. התוספים מתווספים על ידי העלאת הקבצים שלהם לתיקיית `/plugins` במאגר ה-GitHub של wpcomvip של האפליקציה ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP מבקש בקשת משיכה (pull request) נפרדת עבור כל תוסף.

כל סביבה נפרסת מענף אחד של המאגר. הענף מוצג ב-VIP Dashboard תחת `Code > Repository Management` עבור הסביבה הנבחרת. בפקודות הבאות, החליפו את `<repository>` בשם המאגר ואת `<non-production-branch>` בענף שמפריס לסביבה שאינה סביבת ייצור:

[inline-code-attrs-start title = 'הוספת תוסף FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

הארכיון הוא המהדורה הנוכחית מ-[wordpress.org](https://wordpress.org/plugins/fastcomments/). הוא מתפרק ל-`plugins/fastcomments`, והקובץ הראשי של התוסף הוא `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

פתחו בקשת משיכה מ-`add/fastcomments` מול הענף שאינו ענף הייצור. מיזוגה מפריס את הקוד לסביבה זו. לאחר הבדיקות, פתחו בקשת משיכה שנייה מ-`add/fastcomments` מול הענף שמפריס לסביבת הייצור.

שלבים אלה חלים על סביבות המשתמשות ב-Default Deployment. סביבה המשתמשת ב-Custom Deployment מפריסה קוד ממאגר אחר. במקרה כזה, הוסיפו את התוסף לתיקיית `/plugins` שם.

#### מערכת הקבצים

מכולות האפליקציה ב-WordPress VIP הן לקריאה בלבד, ותוספים שכותבים קבצים למערכת הקבצים המקומית אינם עובדים ללא שינויים ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). תוסף FastComments אינו כותב קבצים. הוא מאחסן את ההגדרות שלו כאפשרויות (options) של WordPress ואת מצב הסנכרון שלו בשתי טבלאות מסד נתונים, `fastcomments_comment_ids` ו-`fastcomments_event_ids`, עם קידומת הטבלאות של האתר.

#### בקשות יוצאות

כל התקשורת בין התוסף ל-FastComments היא HTTPS יוצא משרת ה-WordPress אל `fastcomments.com`, או `eu.fastcomments.com` עבור חשבונות EU, דרך ה-WordPress HTTP API. FastComments אינו פותח חיבורים נכנסים לאתר.

התוסף שולח בקשות אלה במהלך ההתקנה, בעת הרצת הסנכרון, כאשר מנהל משתמש בהגדרות הסנכרון וה-SSO של התוסף, ו, כאשר SSO מופעל, בעת יצירה או שינוי של משתמש WordPress. הוא אינו שולח בקשות ל-FastComments בעת הצגת פוסט. הדפדפן של המבקר טוען את התגובות.