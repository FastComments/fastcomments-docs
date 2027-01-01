מטמון העמודים של WordPress VIP שומר תגובות `200` למשך 30 דקות כברירת מחדל ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). הווידג'ט של FastComments מוצג בדפדפן של המבקר: ה-HTML השמור במטמון מכיל אלמנט `<div id="fastcomments-widget">` וסקריפט שנטען מ-`cdn.fastcomments.com` (`cdn-eu.fastcomments.com` עבור חשבונות EU). עבור מבקרים שאינם מחוברים ל-WordPress, תצורת הווידג'ט בעמוד מזהה רק את הפוסט, ולכן אותו עמוד שמור במטמון יכול להיות מוצג לכולם. תגובות חדשות מופיעות ללא צורך בריקון המטמון.

#### משתמשים מחוברים ו-SSO

כאשר אפשרות ה-SSO של התוסף מופעלת, כל עמוד כולל מטען SSO עבור משתמש ה-WordPress המחובר. בקשות של משתמשי WordPress מחוברים עוקפות את מטמון העמודים, ולכן עמוד המכיל את מטען ה-SSO של משתמש אחד אינו מוצג למבקר אחר.

הכלל הזה חל גם על עמוד ההגדרה של התוסף ועל בקשות ה-REST API שלו, הנשלחות עם קובץ ה-cookie של ההתחברות של המנהל.

#### ריקון המטמון לאחר ההגדרה

עמודים שנשמרו במטמון לפני השלמת הגדרת FastComments מכילים את אזור התגובות הקודם של ערכת העיצוב עד לפקיעת תוקף רשומת המטמון שלהם. כדי לעדכן עמודים ספציפיים באופן מיידי, השתמשו באחד מ[כלי ריקון מטמון העמודים](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- סרגל הכלים של מנהל ה-WordPress: פתחו את הפוסט בזמן שאתם מחוברים ולחצו על `Purge Page Cache`.
- מנהל ה-WordPress: עברו אל `VIP > Purge Cache`, בחרו `Purge a specific URL`, והזינו את ה-URL המלא.
- לוח הבקרה של VIP: בחרו את הסביבה, עברו אל `Performance > Cache`, הזינו עד 4,000 כתובות URL, אחת בכל שורה, ובחרו `Purge`.
- VIP-CLI: העבירו את כתובות ה-URL אל `cache purge-url`:

[inline-code-attrs-start title = 'ריקון פוסטים עם VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

ב-`VIP > Purge Cache` קיימת גם אפשרות לרוקן את המטמון של האתר כולו. WordPress VIP מזהירה כי ריקון מלא עלול לגרום לחוסר יציבות זמני ולבעיות ביצועים. עמודים שמורים במטמון מתעדכנים תוך 30 דקות גם בלעדיו.