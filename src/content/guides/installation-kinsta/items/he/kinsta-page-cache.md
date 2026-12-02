Kinsta מבצעת מטמון של עמודים מלאים ברמת השרת, וכאשר Edge Caching מופעל, גם ברשת של Cloudflare. FastComments עובד עם שני המטמונים ללא אי-הכללות או כללי מטמון.

#### מבקרים אנונימיים

התוסף מפיק אלמנט `<div id="fastcomments-widget">` וסקריפט שנטען מ-`cdn.fastcomments.com` וקורא ל-`FastCommentsUI`. התגובות נטענות בדפדפן של המבקר, ולא מוטמעות ב-HTML. עבור מבקרים שאינם מחוברים ל-WordPress, תצורת הווידג'ט בעמוד מזהה רק את הפוסט, ולכן אותו עמוד במטמון יכול להיות מוגש לכולם. תגובות חדשות מופיעות ללא צורך בניקוי המטמון.

#### משתמשים מחוברים ו-SSO

כאשר SSO מופעל בתוסף, ה-HTML של העמוד מכיל את ה-payload של SSO עבור משתמש ה-WordPress המחובר. Kinsta אינה מגישה עמודים ממטמון למשתמשים מחוברים:

- מטמון השרת של Kinsta מזהה את עוגיות ההתחברות של WordPress ומדלג על המטמון עבור בקשות אלה ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching מדלג על המטמון בכל מקום שבו משתמש מחובר ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

לכן ה-payload של SSO של משתמש לעולם לא נשמר בעמוד במטמון ולא מוגש למבקר אחר. הגדרת SSO מתוארת ב[מדריך ל-WordPress](/guide-installation-wordpress.html).

#### ניקוי המטמון

נקו את המטמון לאחר התקנה, הגדרה או הסרה של התוסף, כך שעמודים במטמון יקלטו את השינוי. עמודים במטמון פגים לאחר 24 שעות כברירת מחדל.

- ב-MyKinsta, עברו אל `Sites > sitename > Caching > Server Caching` ולחצו על `Clear cache`. אם Edge Caching מופעל, נקו גם אותו תחת `Caching > Edge Caching`, מה שמנקה רק את מטמון הקצה.
- בלוח הבקרה של WordPress, לחצו על `Clear Caches` בסרגל הכלים של המנהל, או השתמשו בעמוד `Kinsta Cache` בניווט השמאלי. שניהם מסופקים על ידי תוסף ה-MU של Kinsta, שמותקן באתרים של Kinsta.
- באמצעות WP-CLI דרך SSH, הריצו `wp kinsta cache purge --all`.

התאמות אישיות של הווידג'ט שנעשו בלוח הבקרה של FastComments אינן דורשות ניקוי מטמון, מכיוון שהווידג'ט טוען אותן בדפדפן.