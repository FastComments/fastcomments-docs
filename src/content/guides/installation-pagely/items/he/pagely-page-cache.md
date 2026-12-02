PressCACHE הוא מטמון העמודים מבוסס ה-NGINX של Pagely. הווידג'ט של FastComments מוצג בדפדפן של המבקר: ה-HTML השמור במטמון מכיל אלמנט `<div id="fastcomments-widget">` וסקריפט שנטען מ-`cdn.fastcomments.com` (`cdn-eu.fastcomments.com` עבור חשבונות EU). עבור מבקרים שאינם מחוברים ל-WordPress, תצורת הווידג'ט בעמוד מזהה רק את הפוסט, ולכן אותו עמוד במטמון יכול להיות מוגש לכולם. תגובות חדשות מופיעות ללא צורך בריקון המטמון.

#### ריקון המטמון לאחר ההפעלה

עמודים שנשמרו במטמון לפני הפעלת התוסף עדיין מכילים את אזור התגובות הקודם של ערכת העיצוב. PressCACHE [מרוקן עמודים רלוונטיים באופן אוטומטי](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) כאשר פוסט משתנה או מתפרסם, אך הפעלת תוסף אינה משנה אף פוסט. רוקנו את כל העמודים במטמון פעם אחת לאחר שהגדרת FastComments מסתיימת, באמצעות אחת מהשיטות ב[הוראות הריקון של Pagely](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site):

- ניהול WordPress: לחצו על `Pagely`, ואז על `App Dashboard`, והקישו על `Purge All Caches + CDN`.
- לוח הבקרה של Atomic: לחצו על `Apps` בתפריט השמאלי, בחרו את האפליקציה, לחצו על סמל ה-CDN מתחת לשם האפליקציה, ולחצו על `Purge Cache`. התאריך `Last Purged` מתעדכן לשעה הנוכחית.
- WP-CLI דרך SSH, מספריית הבית של האתר ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'ריקון מטמון העמודים וה-CDN של Pagely'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### משתמשים מחוברים ו-SSO

כאשר אפשרות ה-SSO של התוסף מופעלת, כל עמוד כולל מטען SSO עבור משתמש ה-WordPress המחובר. PressCACHE אינו מגיש עמודים מהמטמון למבקרים המחוברים ל-WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), ולכן עמוד המכיל את מטען ה-SSO של משתמש אחד אינו מוגש למבקר אחר.

Pagely יכולה להגדיר [מפתחות מטמון מותאמים אישית](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), כולל מפתח שמגיש עמודים מהמטמון למשתמשים מחוברים. אין להשתמש בכלל ששומר עמודים במטמון עבור משתמשים מחוברים כאשר SSO של FastComments מופעל.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) מספק את הנכסים הסטטיים של האתר, כגון CSS, JavaScript, תמונות וגופנים. הסקריפט של FastComments ובקשות ה-API של הווידג'ט פונות לשרתי FastComments ולא לדומיין של האתר, ולכן PressCDN אינו שומר אותם במטמון.