התוסף מעתיק תגובות חדשות, עריכות ומחיקות מ-FastComments למסד הנתונים של WordPress באמצעות אירוע WP-Cron בשם `fastcomments_cron_hook`. את המרווח קובעים באמצעות `Sync Interval` תחת `Advanced Settings` בעמוד התוסף של FastComments: כל 24 שעות (ברירת המחדל), כל שעה, כל 15 דקות או כל 5 דקות. ייבוא תגובות ראשוני גדול ממשיך לרוץ ברקע באמצעות אירועי WP-Cron חד-פעמיים.

#### התנהגות ברירת המחדל של WP-Cron

כברירת מחדל, WP-Cron בודק אירועים שהגיע זמנם בעת טעינת עמוד, ולכן אירועים רצים רק כאשר האתר מקבל תעבורה. WP Engine מתעד שתעבורה נמוכה היא הסיבה הנפוצה ביותר לכך שאירוע מפספס את הזמן המתוכנן שלו ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). צפיות בעמודים המוגשות ממטמון העמודים אינן מעובדות על ידי PHP ואינן מפעילות את WP-Cron, ולכן באתר שבו רוב התעבורה האנונימית נמצאת במטמון, סנכרון FastComments עשוי לרוץ מאוחר מהמרווח שנבחר.

#### הפעלת Alternate Cron

Alternate Cron של WP Engine הוא שירות בשרת שמבקש את `wp-cron.php` בכל דקה ומריץ אירועים שהגיע זמנם. יש להפעיל אותו בכל סביבה שבה התוסף פעיל:

1. ב-User Portal של WP Engine, עברו לעמוד `Sites` ובחרו את הסביבה.
2. לחצו על `Utilities` בתפריט השמאלי. ייתכן שתצטרכו להרחיב את התפריט הנפתח `Advanced`.
3. הפעילו את המתג `Alternate cron`.

Alternate Cron מגדיר `define( 'DISABLE_WP_CRON', true );` ב-`wp-config.php` של הסביבה. הוספת שורה זו באופן ידני אינה מפעילה את Alternate Cron.

Alternate Cron עובד עם הגנת הסיסמה של WP Engine. הוא אינו עובד בסביבות המוגנות בשיטות אחרות, כגון אימות בסיסי (basic authentication), מכיוון ש-`wp-cron.php` חייב להישאר נגיש לציבור. WP-Cron גם אינו עובד באתרים מאחורי אימות בסיסי.

#### בדיקת אירוע הסנכרון

דרך SSH, ניתן להציג את אירוע הסנכרון ואת זמן ההרצה הבא שלו באמצעות WP-CLI, או להריץ אותו מיד:

[inline-code-attrs-start title = 'בדיקת אירוע הסנכרון של FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

ניתן להתחיל סנכרון גם מעמוד התוסף של FastComments באמצעות `Manually Sync`.