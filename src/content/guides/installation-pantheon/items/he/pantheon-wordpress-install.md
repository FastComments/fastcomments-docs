ב-Pantheon, ניתן להוסיף או לשנות קוד רק בסביבת Dev (ובסביבות Multidev). סביבות Test ו-Live מקבלות קוד באמצעות deploys, והקוד שלהן הוא לקריאה בלבד. התקנת תוסף מלוח הבקרה של WordPress עובדת רק ב-Dev במצב חיבור SFTP. אם WordPress מבקש פרטי FTP, הסביבה או מצב החיבור שגויים.

#### התקנה ב-Dev

1. בלוח הבקרה של האתר ב-Pantheon, פתחו את הכרטיסייה `Dev`, בחרו `Code`, והגדירו את מצב החיבור ל-`SFTP`.
2. לחצו על `Site Admin` כדי לפתוח את לוח הבקרה של WordPress ב-Dev.
3. עברו אל `Plugins > Add New`, חפשו `FastComments`, ולחצו על `Install Now`.
4. חזרו ללוח הבקרה של האתר, סקרו את השינויים הממתינים, הזינו הודעת commit, ולחצו על `Commit`.

התוסף זמין גם בכתובת [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). אתרים המבוססים על ה-upstream של Pantheon בשם `wordpress-composer-managed` מוסיפים תוספים באמצעות Composer, מהמראה (mirror) של WordPress.org המוגדר ב-`composer.json` של האתר (WPackagist או WP Packages).

#### פריסה ל-Test ול-Live

1. פתחו את הכרטיסייה `Test`, בחרו `Deploys`, ולחצו על `Deploy Code from Development to Test Environment`.
2. פתחו את הכרטיסייה `Live`, בחרו `Deploys`, ולחצו על `Deploy Code from Test to Live Environment`.

הפעלת התוסף נשמרת במסד הנתונים, ולכל סביבה יש מסד נתונים משלה. הפעילו את התוסף בכל סביבה שבה אתם רוצים את FastComments, מתוך `Plugins` בלוח הבקרה של WordPress באותה סביבה.

אותם שלבים באמצעות Terminus:

[inline-code-attrs-start title = 'התקנה ופריסה עם Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### הרצת ההגדרה ב-Live

לחצו על `FastComments` בניווט השמאלי של WordPress באתר ה-Live ועקבו אחר שלבי ההגדרה. מסד הנתונים של Live מכיל את התגובות הנוכחיות של האתר, ולכן יש להריץ את ההגדרה שם כדי להעלות אותן אל FastComments. ההגדרה מתוארת ב[מדריך ל-WordPress](/guide-installation-wordpress.html).

#### דרישות רשת

כל הבקשות שהתוסף שולח הן בקשות HTTPS יוצאות מ-Pantheon אל `fastcomments.com`, או אל `eu.fastcomments.com` עבור חשבונות ב-EU. נתיבי ה-REST של התוסף תחת `/wp-json/fastcomments/v1/api/` משמשים את דפי הניהול של התוסף ודורשים הרשאות מנהל מערכת.