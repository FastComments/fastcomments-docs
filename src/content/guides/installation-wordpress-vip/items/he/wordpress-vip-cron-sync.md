התוסף מעתיק תגובות חדשות, עריכות ומחיקות מ-FastComments למסד הנתונים של WordPress באמצעות אירוע WP-Cron בשם `fastcomments_cron_hook`. העותק נשמר לצורכי גיבוי ועבור תוספים שקוראים תגובות של WordPress. התגובות מוצגות למבקרים מ-FastComments, ולכן לוח הזמנים של הסנכרון אינו משפיע על מה שהמבקרים רואים.

#### כיצד WordPress VIP מריץ Cron

WordPress VIP מריץ אירועי WP-Cron באמצעות התוסף Cron Control. Runner בודק אירועים שהגיע מועדם כל 30 שניות ומריץ אותם בקונטיינרים נפרדים מאלה שמשרתים בקשות אינטרנט. צפיות בעמודים אינן מפעילות cron, ו-`wp-cron.php` מנוטרל ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

סנכרון FastComments משתמש בפונקציות WP-Cron הסטנדרטיות ואינו דורש הגדרת Cron Control. הוא פועל לפי לוח הזמנים ללא תלות בתנועת האתר או במטמון עמודים.

#### מרווח סנכרון

המרווח נקבע באמצעות `Sync Interval` תחת `Advanced Settings` בעמוד התוסף של FastComments:

- כל 24 שעות (ברירת מחדל)
- כל שעה
- כל 15 דקות
- כל 5 דקות

התיעוד של WordPress VIP קובע שאירועי cron המתרחשים בתדירות גבוהה מכל 15 דקות [עשויים להשפיע משמעותית על ביצועי האתר](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). השתמשו במרווח של 15 דקות או יותר.

#### העלאת תגובות ראשונית

אם עמוד ההתקנה נסגר בזמן העלאת תגובות קיימות, ההעלאה ממשיכה באמצעות אירועים חד-פעמיים בהוק `fastcomments_send_comments_continue_hook`. כל אירוע שולח תגובות במשך כ-15 שניות ומתזמן את האירוע הבא, עד להעלאת כל התגובות.

#### בדיקת אירוע הסנכרון

עם VIP-CLI, ניתן להציג את אירוע הסנכרון ומועד ההרצה הבא שלו, או להריץ אותו מיד:

[inline-code-attrs-start title = 'בדיקת אירוע הסנכרון של FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

ברשת multisite, הוסיפו `--url=<site-url>` לבחירת האתר.

ניתן להתחיל סנכרון גם מעמוד התוסף של FastComments באמצעות `Manually Sync`. האירוע יוצא ללא סנכרון בסביבה שבה FastComments מושהה, כמתואר ב-[סביבות וסנכרון נתונים](#wordpress-vip-environments).