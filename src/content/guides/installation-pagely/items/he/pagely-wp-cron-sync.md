התוסף מעתיק תגובות חדשות, עריכות ומחיקות מ-FastComments למסד הנתונים של וורדפרס באמצעות אירוע WP-Cron, `fastcomments_cron_hook`. המרווח נקבע באמצעות `Sync Interval` תחת `Advanced Settings` בעמוד התוסף של FastComments: כל 24 שעות (ברירת המחדל), כל שעה, כל 15 דקות או כל 5 דקות. ייבוא תגובות ראשוני גדול ממשיך לרוץ ברקע באמצעות אירועי WP-Cron חד-פעמיים.

#### כיצד Pagely מריצה WP-Cron

ב-Pagely, WP-Cron אינו רץ בעת טעינת עמודים. cron ברמת השרת מריץ משימות מתוזמנות של וורדפרס כל שלוש דקות כברירת מחדל בתוכניות VPS, וניתן להתאים את המרווח ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). הסנכרון של FastComments רץ לפי הלוח המתוזמן בין אם עמודים מוגשים מהמטמון ובין אם לא, עד כשלוש דקות לאחר המועד שנקבע. אין צורך בשינוי תצורה.

לוח הבקרה של וורדפרס עשוי להציג הודעה ש-`DISABLE_WP_CRON` מוגדר כ-true ושמשימות מתוזמנות אינן רצות. Pagely מתעדת הודעה זו כהתנהגות צפויה: משימות מתוזמנות מורצות במקום זאת על ידי cron השרת ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### בדיקת אירוע הסנכרון

דרך SSH, ניתן להציג את אירוע הסנכרון ואת מועד ההרצה הבא שלו באמצעות WP-CLI, או להריץ אותו מיד:

[inline-code-attrs-start title = 'בדיקת אירוע הסנכרון של FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

ניתן להתחיל סנכרון גם מעמוד התוסף של FastComments באמצעות `Manually Sync`.