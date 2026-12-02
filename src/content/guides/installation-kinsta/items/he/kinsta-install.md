אתרי Kinsta משתמשים במתקין הפלאגינים הסטנדרטי של WordPress. MyKinsta יכול לעדכן, להפעיל ולכבות פלאגינים שכבר מותקנים, אך פלאגינים חדשים מותקנים מתוך WordPress.

#### התקנה מתוך WordPress

1. התחברו ללוח הבקרה של WordPress של האתר.
2. עברו אל `Plugins > Add New` וחפשו `FastComments`.
3. לחצו על `Install Now`, ולאחר מכן על `Activate`.

ניתן גם להוריד את הפלאגין מ-[wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) ולהעלות אותו באמצעות `Plugins > Add New > Upload Plugin`.

FastComments אינו מופיע ב[רשימת הפלאגינים האסורים והלא תואמים](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) של Kinsta, ולכן Kinsta אינו חוסם את ההתקנה.

#### הרצת ההתקנה הראשונית

לחצו על `FastComments` בניווט השמאלי של WordPress ועקבו אחר שלבי ההתקנה. ההתקנה יוצרת או מקשרת את חשבון ה-FastComments שלכם, שואלת האם החשבון מתארח באיחוד האירופי, ויכולה להעלות תגובות WordPress קיימות. השלבים מתוארים ב[מדריך ל-WordPress](/guide-installation-wordpress.html).

הריצו את ההתקנה בסביבת ה-Live, שמכילה את התגובות הנוכחיות של האתר. ראו `Staging Environments and Domains` לפני בדיקה בסביבת Staging של Kinsta.

#### דרישות רשת

כל הבקשות שהפלאגין שולח הן בקשות HTTPS יוצאות משרת Kinsta אל `fastcomments.com`, או אל `eu.fastcomments.com` עבור חשבונות באיחוד האירופי. נתיבי ה-REST של הפלאגין תחת `/wp-json/fastcomments/v1/api/` משמשים את דפי הניהול של הפלאגין ודורשים הרשאות מנהל מערכת. אין צורך בכללי חומת אש נכנסים או בשינויי תצורה של Kinsta.