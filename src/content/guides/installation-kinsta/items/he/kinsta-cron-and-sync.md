התוסף מעתיק תגובות מ-FastComments בחזרה למסד הנתונים של WordPress באמצעות אירוע WP-Cron, `fastcomments_cron_hook`. העותק נשמר לצורכי גיבוי ועבור תוספים שקוראים תגובות של WordPress. התגובות מוצגות למבקרים מ-FastComments, ולכן לוח הזמנים של הסנכרון אינו משפיע על מה שהמבקרים רואים.

#### מרווח סנכרון

בחרו באיזו תדירות הסנכרון ירוץ באמצעות ההגדרה `Sync Interval` בדף `Advanced Settings` של התוסף:

- כל 24 שעות (ברירת מחדל)
- כל שעה
- כל 15 דקות
- כל 5 דקות

#### כיצד Kinsta מריצה WP-Cron

Kinsta מריצה משימת cron ברמת השרת בכל אתר שמריץ WP-Cron כל 15 דקות ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress מריץ WP-Cron גם במהלך בקשות דף שמגיעות ל-WordPress, אלא אם `DISABLE_WP_CRON` מוגדר ל-`true` ב-`wp-config.php`. דפים המוגשים ממטמון הדפים של Kinsta אינם מגיעים ל-WordPress.

עם משימת ה-cron של השרת, המרווחים היומיים, השעתיים ושל 15 הדקות פועלים לפי לוח הזמנים ללא תצורה נוספת. מרווח 5 הדקות פועל רק בתדירות שבה WP-Cron רץ. תמיכת Kinsta יכולה להקטין את מרווח משימת ה-cron של השרת עבור אתר, ומרווח המינימום ש-Kinsta מאפשרת למשימות cron של שרת הוא 5 דקות ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### העלאת תגובות ראשונית

במהלך ההתקנה, התוסף מעלה תגובות WordPress קיימות ל-FastComments בזמן שדף ההתקנה פתוח. אם דף ההתקנה נסגר לפני שההעלאה מסתיימת, ההעלאה ממשיכה באמצעות אירועי WP-Cron חד-פעמיים, כך שהיא מתקדמת בכל פעם ש-WP-Cron רץ: כל 15 דקות ממשימת ה-cron של השרת של Kinsta, או מוקדם יותר בבקשות שמגיעות ל-WordPress. השאירו את דף ההתקנה פתוח עד להשלמת ההעלאה.

#### הפעלת הסנכרון באופן ידני

ניתן להתחיל את הסנכרון בכל עת מלוח הבקרה של התוסף באמצעות `Manually Sync`, כפי שמתואר ב-[מדריך WordPress](/guide-installation-wordpress.html). דרך SSH, ניתן להריץ את האירוע ישירות עם WP-CLI:

[inline-code-attrs-start title = 'הרצת סנכרון FastComments עם WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]