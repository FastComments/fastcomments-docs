הפלאגין מעתיק תגובות מ-FastComments בחזרה למסד הנתונים של וורדפרס באמצעות אירוע WP-Cron, `fastcomments_cron_hook`. העותק נשמר לצורכי גיבוי ועבור פלאגינים שקוראים תגובות של וורדפרס. התגובות מוצגות למבקרים מ-FastComments, ולכן לוח הזמנים של הסנכרון אינו משפיע על מה שהמבקרים רואים.

#### מרווח הסנכרון

בחרו באיזו תדירות הסנכרון ירוץ באמצעות ההגדרה `Sync Interval` בדף ה-`Advanced Settings` של הפלאגין:

- כל 24 שעות (ברירת מחדל)
- כל שעה
- כל 15 דקות
- כל 5 דקות

#### כיצד Pantheon מריץ WP-Cron

ה-upstream של וורדפרס ב-Pantheon משבית את WP-Cron בבקשות עמודים. במקום זאת, Pantheon Cron מריץ `wp cron event run --due-now` פעם בשעה בכל סביבה. הרצה זו אינה מתבצעת בסביבות שאינן פעילות וכבר כבו, והרצת cron יכולה להימשך 180 שניות לכל היותר ([תיעוד Pantheon: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

המרווחים `Every 24 hours` ו-`Every hour` רצים לפי לוח הזמנים עם Pantheon Cron. המרווחים `Every 15 minutes` ו-`Every 5 minutes` רצים לכל היותר פעם בשעה, אלא אם שירות חיצוני קורא ל-cron של האתר. כדי להריץ cron בתדירות גבוהה יותר, התיעוד של Pantheon מתאר השבתה של WP-Cron ב-`wp-config.php` מעל ה-`require_once` של `wp-config-pantheon.php`, וקריאה ל-`https://example.com/wp-cron.php?doing_wp_cron` משירות cron חיצוני, למשל כל 15 דקות.

ב-WordPress Multisite, Pantheon Cron מושבת כברירת מחדל ו-WP-Cron הרגיל רץ בבקשות עמודים.

#### העלאת תגובות ראשונית

במהלך ההתקנה, הפלאגין מעלה תגובות וורדפרס קיימות ל-FastComments בזמן שדף ההתקנה פתוח. אם דף ההתקנה נסגר לפני שההעלאה מסתיימת, ההעלאה ממשיכה באמצעות אירועי WP-Cron חד-פעמיים, שב-Pantheon רצים עם Pantheon Cron פעם בשעה. השאירו את דף ההתקנה פתוח עד להשלמת ההעלאה.

#### הפעלת הסנכרון באופן ידני

ניתן להתחיל את הסנכרון בכל עת מלוח הבקרה של הפלאגין באמצעות `Manually Sync`, כפי שמתואר ב-[מדריך וורדפרס](/guide-installation-wordpress.html). עם Terminus, הריצו את אירועי ה-WP-Cron המיועדים של סביבה:

[inline-code-attrs-start title = 'הרצת אירועי Cron מיועדים עם Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]