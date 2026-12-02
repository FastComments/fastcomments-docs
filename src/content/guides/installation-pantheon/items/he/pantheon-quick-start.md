הקוד מתווסף בסביבת Dev ונפרס לסביבות Test ו-Live. לכל סביבה יש מסד נתונים משלה, ולכן התוסף או המודול מופעלים ומוגדרים בכל סביבה בנפרד.

#### WordPress

1. הגדר את סביבת Dev למצב חיבור SFTP, התקן את התוסף של FastComments דרך `Plugins > Add New` בלוח הניהול של WordPress באתר Dev, ובצע commit לשינוי ב-Pantheon Site Dashboard.
2. פרוס את הקוד לסביבות Test ו-Live, והפעל את התוסף ב-Live.
3. הרץ את הגדרת FastComments ב-Live.
4. לפי בחירתך, בחר `Every hour` כ-`Sync Interval` ב-`Advanced Settings` של התוסף. Pantheon Cron מריץ את WP-Cron פעם בשעה.

#### Drupal

1. בשיבוט מקומי של מאגר האתר, הרץ `composer require drupal/fcom`, בצע commit ל-`composer.json` ול-`composer.lock`, ודחוף ל-Dev.
2. הפעל את המודול באמצעות `terminus drush <site>.dev -- en fastcomments -y`, והגדר אותו בכתובת `/admin/config/content/fastcomments`.
3. פרוס את הקוד לסביבות Test ו-Live, ואז הפעל והגדר את המודול בכל סביבה.

#### שניהם

הוסף את הדומיין המותאם אישית של האתר ואת הדומיינים של `pantheonsite.io` בהם אתה משתמש ב[דף הגדרת הדומיינים](https://fastcomments.com/auth/my-account/configure-domains). אין צורך לשנות הגדרות Global CDN.