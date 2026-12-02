WP Engine שומר במטמון דפים למשך 600 שניות (10 דקות) כברירת מחדל ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). הווידג'ט של FastComments מוצג בדפדפן של המבקר: ה-HTML השמור במטמון מכיל אלמנט `<div id="fastcomments-widget">` וסקריפט שנטען מ-`cdn.fastcomments.com` (`cdn-eu.fastcomments.com` עבור חשבונות EU). עבור מבקרים שאינם מחוברים ל-WordPress, תצורת הווידג'ט בדף מזהה רק את הפוסט, ולכן אותו דף שמור במטמון יכול להיות מוצג לכולם. תגובות חדשות מופיעות ללא צורך בניקוי המטמון.

#### ניקוי המטמון לאחר ההפעלה

דפים שנשמרו במטמון לפני הפעלת התוסף עדיין מכילים את אזור התגובות הקודם של ערכת העיצוב עד לפקיעת תוקף ערך המטמון שלהם. כדי לעדכן אותם באופן מיידי, נקו את המטמון פעם אחת לאחר שהגדרת FastComments מסתיימת, באמצעות אחת משתי השיטות מתוך [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- ניהול WordPress: לחצו על הכרטיסייה `WP Engine` בתפריט הראשי, בחרו `Caching`, ולחצו על `Clear All Caches`.
- User Portal: בדף `Sites`, לחצו על שם הסביבה, בחרו `Cache` בתפריט השמאלי (תחת `Manage`), ובחרו `Clear all caches`.

`Clear All Caches` מנקה גם את Edge Full Page Cache כאשר הוא מופעל.

#### משתמשים מחוברים ו-SSO

כאשר אפשרות ה-SSO של התוסף מופעלת, כל דף כולל מטען SSO עבור משתמש ה-WordPress המחובר. החרגות ברירת המחדל של המטמון של WP Engine כוללות כל בקשה עם עוגייה ששמה מכיל `wordpress_` ויש לה ערך שנקבע, מה שמכסה את עוגיית `wordpress_logged_in_`, ו-WP Engine מציינת ש[סשנים של משתמשים מחוברים עוקפים את מטמון הדפים](https://wpengine.com/support/cookies-and-php-sessions/). לכן דף המכיל מטען SSO של משתמש אחד אינו מוצג למבקר אחר.

החרגה זו חלה גם על בקשות ה-REST API של התוסף מדף ההגדרות, הנשלחות עם עוגיית ההתחברות של המנהל.

#### Edge Full Page Cache וה-CDN

Edge Full Page Cache (EFPC) שומר את ה-HTML של דפים ברשת של WP Engine עבור דומיינים ב-Global Edge Security או ב-Advanced Network. התיעוד של WP Engine מציין ש-EFPC אינו מכבד החרגות עוגיות מותאמות אישית, ושדפים המייצרים תוכן מותאם אישית ב-PHP, כגון דפים מתוספי חברות ו-LMS, עשויים שלא לפעול כראוי איתו. אם EFPC מופעל עבור הדומיין ו-SSO של FastComments מופעל, ודאו שדפים של משתמשים מחוברים אינם משותפים: התחברו ל-WordPress ופתחו פוסט, ולאחר מכן פתחו את אותו פוסט בחלון דפדפן פרטי. הווידג'ט בחלון הפרטי לא יכול להציג אתכם כמחוברים.

ה-CDN של WP Engine מספק את הנכסים הסטטיים של האתר. הסקריפט של FastComments ובקשות ה-API של הווידג'ט פונות לשרתי FastComments ולא לדומיין של האתר, ולכן ה-CDN של WP Engine אינו שומר אותן במטמון.